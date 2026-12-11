Een **ID-Email plugin voor Kubernetes** koppel je het schoonst als een combinatie van een **Custom Resource Definition (CRD)** en een **`kubectl`-plugin (`kubectl-idmail`)**. Hiermee beheer je cryptografisch geverifieerde e-mailidentiteiten (DKIM, DANE/TLSA, SPF/DMARC en een OIDC/DID-identiteitsanker) declaratief als Kubernetes-objecten, volledig lokaal en zonder afhankelijkheid van externe cloudproviders.

---

## 1. Architectuur van de plugin

* **CRD (`IDEmailIdentity`):** Legt het e-mailadres, domein, de identiteitskoppeling (bijv. DID, OIDC-subject of X.509-vingerafdruk) en de mail-routing vast in de Kubernetes API.
* **`kubectl-idmail` CLI-plugin:** Een uitvoerbaar script in je `$PATH` dat lokaal cryptografische sleutels genereert, deze idempotent opslaat als Kubernetes `Secret`, de CRD uitrolt en de benodigde DNS-records (`TXT` DKIM/DMARC/ID-anker) genereert.
* **Mail Gateway Pod + ID-Signer Sidecar:** Een Postfix/Stalwart-container gekoppeld aan een lichtgewicht verificatie-sidecar die uitgaande e-mail ondertekent met de gemounte `Secret` en inkomende identiteitsheaders valideert.

---

## 2. Custom Resource Definition (`idemail-crd.yaml`)

Sla dit manifest op als `idemail-crd.yaml` en pas het toe met `kubectl apply -f idemail-crd.yaml`.

```yaml
apiVersion: apiextensions.k8s.io/v1
kind: CustomResourceDefinition
metadata:
  name: idemailidentities.mail.sovereign.io
spec:
  group: mail.sovereign.io
  names:
    kind: IDEmailIdentity
    listKind: IDEmailIdentityList
    plural: idemailidentities
    singular: idemailidentity
    shortNames:
      - idmail
  scope: Namespaced
  versions:
    - name: v1alpha1
      served: true
      storage: true
      schema:
        openAPIV3Schema:
          type: object
          properties:
            spec:
              type: object
              required: ["email", "domain", "dkimSelector", "identityUri"]
              properties:
                email:
                  type: string
                  description: "Volledig e-mailadres gekoppeld aan de identiteit."
                domain:
                  type: string
                  description: "Primair maildomein."
                dkimSelector:
                  type: string
                  default: "k8s2026"
                identityUri:
                  type: string
                  description: "Verifieerbaar identiteitsanker (bijv. did:web:... of Solid WebID)."
                dkimSecretName:
                  type: string
                  description: "Naam van de Kubernetes Secret met de DKIM private key."
                requireDane:
                  type: boolean
                  default: true
                enforceMtaSts:
                  type: boolean
                  default: true
      additionalPrinterColumns:
        - name: Email
          type: string
          jsonPath: .spec.email
        - name: Identity
          type: string
          jsonPath: .spec.identityUri
        - name: Selector
          type: string
          jsonPath: .spec.dkimSelector
        - name: Age
          type: date
          jsonPath: .metadata.creationTimestamp

```

---

## 3. De `kubectl`-plugin (`kubectl-idmail`)

Kubernetes herkent elk uitvoerbaar bestand met het voorvoegsel `kubectl-` in je `$PATH` automatisch als subcommando.

Sla onderstaand script op als `/usr/local/bin/kubectl-idmail` en maak het uitvoerbaar met `chmod +x /usr/local/bin/kubectl-idmail`.

```bash
#!/usr/bin/env bash
set -euo pipefail

NAMESPACE="${K8S_IDMAIL_NS:-mail-system}"

usage() {
  cat <<EOF
Gebruik:
  kubectl idmail create <naam> <email> <identity-uri> [selector]
  kubectl idmail dns <naam>
  kubectl idmail status
  kubectl idmail rotate <naam> <nieuwe-selector>

Omgevingsvariabelen:
  K8S_IDMAIL_NS   Doel-namespace (standaard: mail-system)
EOF
  exit 1
}

ensure_namespace() {
  kubectl get ns "$NAMESPACE" >/dev/null 2>&1 || kubectl create ns "$NAMESPACE"
}

cmd_create() {
  local name="$1"
  local email="$2"
  local identity_uri="$3"
  local selector="${4:-k8s$(date +%Y%m)}"
  local domain="${email#*@}"
  local secret_name="idmail-dkim-${name}"

  ensure_namespace

  local tmpdir
  tmpdir="$(mktemp -d)"
  trap 'rm -rf "$tmpdir"' EXIT

  # 1. Genereer RSA-2048 DKIM-sleutelpaar lokaal (RAM/tmpfs)
  openssl genpkey -algorithm RSA -pkeyopt rsa_keygen_bits:2048 \
    -out "${tmpdir}/dkim.private.pem" 2>/dev/null
  openssl rsa -in "${tmpdir}/dkim.private.pem" -pubout \
    -out "${tmpdir}/dkim.public.pem" 2>/dev/null

  # 2. Bereken SHA-256 vingerafdruk van de identiteitskoppeling
  local id_hash
  id_hash="$(printf '%s|%s' "$email" "$identity_uri" | sha256sum | awk '{print $1}')"

  # 3. Sla sleutelpaar + identiteitshash idempotent op in Kubernetes Secret
  kubectl -n "$NAMESPACE" create secret generic "$secret_name" \
    --from-file=dkim.private.pem="${tmpdir}/dkim.private.pem" \
    --from-file=dkim.public.pem="${tmpdir}/dkim.public.pem" \
    --from-literal=identity-sha256="$id_hash" \
    --dry-run=client -o yaml | kubectl apply -f -

  # 4. Pas de IDEmailIdentity CRD toe
  cat <<EOF | kubectl -n "$NAMESPACE" apply -f -
apiVersion: mail.sovereign.io/v1alpha1
kind: IDEmailIdentity
metadata:
  name: ${name}
  labels:
    app.kubernetes.io/managed-by: kubectl-idmail
spec:
  email: "${email}"
  domain: "${domain}"
  dkimSelector: "${selector}"
  identityUri: "${identity_uri}"
  dkimSecretName: "${secret_name}"
  requireDane: true
  enforceMtaSts: true
EOF

  echo "ID-Email identiteit '${name}' aangemaakt in namespace '${NAMESPACE}'."
  cmd_dns "$name"
}

cmd_dns() {
  local name="$1"
  local domain selector secret_name identity_uri pubkey_b64 id_hash

  domain="$(kubectl -n "$NAMESPACE" get idmail "$name" -o jsonpath='{.spec.domain}')"
  selector="$(kubectl -n "$NAMESPACE" get idmail "$name" -o jsonpath='{.spec.dkimSelector}')"
  secret_name="$(kubectl -n "$NAMESPACE" get idmail "$name" -o jsonpath='{.spec.dkimSecretName}')"
  identity_uri="$(kubectl -n "$NAMESPACE" get idmail "$name" -o jsonpath='{.spec.identityUri}')"

  pubkey_b64="$(kubectl -n "$NAMESPACE" get secret "$secret_name" \
    -o jsonpath='{.data.dkim\.public\.pem}' | base64 -d \
    | grep -v '^-----' | tr -d '\n')"

  id_hash="$(kubectl -n "$NAMESPACE" get secret "$secret_name" \
    -o jsonpath='{.data.identity-sha256}' | base64 -d)"

  cat <<EOF

=== Vereiste DNS-records voor ${domain} ===

1. DKIM Record (TXT):
${selector}._domainkey.${domain}.  3600 IN TXT "v=DKIM1; k=rsa; p=${pubkey_b64}"

2. ID-Email Verificatie-anker (TXT):
_idmail.${domain}.                 3600 IN TXT "v=IDMAIL1; uri=${identity_uri}; sha256=${id_hash}"

3. DMARC Policy (TXT):
_dmarc.${domain}.                  3600 IN TXT "v=DMARC1; p=reject; adkim=s; aspf=s; pct=100"

EOF
}

cmd_rotate() {
  local name="$1"
  local new_selector="$2"
  local email identity_uri
  email="$(kubectl -n "$NAMESPACE" get idmail "$name" -o jsonpath='{.spec.email}')"
  identity_uri="$(kubectl -n "$NAMESPACE" get idmail "$name" -o jsonpath='{.spec.identityUri}')"
  echo "Sleutelrotatie gestart voor ${email} met selector ${new_selector}..."
  cmd_create "$name" "$email" "$identity_uri" "$new_selector"
}

cmd_status() {
  kubectl -n "$NAMESPACE" get idmail -o wide
}

[[ $# -lt 1 ]] && usage

case "$1" in
  create) [[ $# -ge 4 ]] || usage; cmd_create "$2" "$3" "$4" "${5:-}" ;;
  dns)    [[ $# -eq 2 ]] || usage; cmd_dns "$2" ;;
  rotate) [[ $# -eq 3 ]] || usage; cmd_rotate "$2" "$3" ;;
  status) cmd_status ;;
  *)      usage ;;
esac

```

---

## 4. Mail Gateway Deployment (`idmail-gateway.yaml`)

Dit manifest koppelt de gegenereerde `Secret` (read-only) aan een zelfgehoste mail-gateway (hier op basis van **Stalwart Mail Server**, een moderne Rust-mailserver met native ondersteuning voor JMAP, IMAP, SMTP, DKIM, ARC en DANE) en schermt het netwerkverkeer af.

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: idmail-gateway
  namespace: mail-system
spec:
  replicas: 1
  selector:
    matchLabels:
      app: idmail-gateway
  template:
    metadata:
      labels:
        app: idmail-gateway
    spec:
      securityContext:
        runAsNonRoot: true
        runAsUser: 1000
        fsGroup: 1000
      containers:
        - name: stalwart-mail
          image: stalwartlabs/mail-server:latest
          ports:
            - name: smtp
              containerPort: 25
            - name: submission
              containerPort: 587
            - name: imaps
              containerPort: 993
            - name: jmap
              containerPort: 443
          volumeMounts:
            - name: dkim-keys
              mountPath: /opt/stalwart-mail/etc/dkim
              readOnly: true
            - name: mail-data
              mountPath: /opt/stalwart-mail/data
          securityContext:
            allowPrivilegeEscalation: false
            readOnlyRootFilesystem: false
      volumes:
        - name: dkim-keys
          secret:
            secretName: idmail-dkim-primair
            defaultMode: 0400
        - name: mail-data
          persistentVolumeClaim:
            claimName: idmail-pvc
---
apiVersion: v1
kind: Service
metadata:
  name: idmail-gateway
  namespace: mail-system
spec:
  type: LoadBalancer
  selector:
    app: idmail-gateway
  ports:
    - name: smtp
      port: 25
      targetPort: 25
    - name: submission
      port: 587
      targetPort: 587
    - name: imaps
      port: 993
      targetPort: 993

```

---

## 5. Gebruik in de praktijk

```bash
# 1. Installeer de CRD
kubectl apply -f idemail-crd.yaml

# 2. Maak een cryptografische ID-Email identiteit aan
kubectl idmail create primair info@jouwdomein.nl "https://jouwdomein.nl/profile/card#me"

# 3. Controleer actieve identiteiten
kubectl idmail status

# 4. Roteer de DKIM-sleutel periodiek
kubectl idmail rotate primair k8s2027q1

```

Wil je dit verder uitbreiden naar een **Go-gebaseerde Kubernetes Operator** die DNS-records (via PowerDNS/BIND9 API) en TLS/DANE-certificaten automatisch synchroniseert zodra je een `IDEmailIdentity` aanmaakt?
