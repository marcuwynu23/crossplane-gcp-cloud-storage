# crossplane-gcp-cloud-storage

This Crossplane project provisions a Google Cloud Storage (GCS) bucket using the Upbound GCP Storage provider (`provider-gcp-storage`).

## Architecture

### Flowchart
```mermaid
graph TD
    A[User] -->|kubectl apply claim| B(Crossplane)
    B -->|Reconcile Composite| C[GCP Storage Provider]
    C -->|Auth via ProviderConfig| D{GCP API}
    D -->|Create| E[GCS Bucket]
    E -->|Readiness| C
    C -->|status| B
    B -->|bucket name, URL| A
```

### Sequence Diagram
```mermaid
sequenceDiagram
    participant U as User
    participant X as Crossplane
    participant P as GCP Storage Provider
    participant G as gcloud CLI
    participant API as GCP Cloud API

    U->>G: gcloud auth application-default login
    G-->>U: Authentication Success
    U->>X: kubectl apply -f claim.yaml
    X->>P: Create Composite (XRD + Composition)
    P->>API: Authenticate using ProviderConfig secret
    P->>API: Create GCS Bucket
    API-->>P: Bucket Provisioned
    P-->>X: Bucket Ready (status.atProvider)
    X-->>U: Outputs (Bucket Name, URL, SelfLink)
```

## Bucket Specifications
- **Storage Class**: `STANDARD` (Required for Always Free Tier).
- **Location**: Restricted to `us-west1`, `us-central1`, or `us-east1` (GCP Always Free Tier regions).
- **Uniform Bucket Level Access**: Enabled.
- **Naming**: The bucket name is derived deterministically from the claim, formatted as `<claim-namespace>-<claim-name>` (e.g., claim `my-assets` in namespace `default` becomes bucket `default-my-assets`). This guarantees a globally unique name without a random suffix.
- **Provisioning Only**: This project creates the bucket resource only; no files or objects are uploaded.

## GCP Free Tier Limits (Always Free)
To stay within the free tier, ensure your usage does not exceed:
- **Storage**: 5 GB-months of Standard Storage.
- **Operations**: 5,000 Class A operations and 50,000 Class B operations per month.
- **Data Transfer**: 1 GB of outbound data transfer per month.

## Prerequisites
1.  **A Kubernetes cluster** with **Crossplane** installed.
    ```bash
    # Add the Crossplane Helm repository
    helm repo add crossplane-stable https://charts.crossplane.io/stable
    helm repo update

    # Install Crossplane
    helm install crossplane crossplane-stable/crossplane --namespace crossplane-system --create-namespace
    ```
2.  **kubectl** [configured](https://kubernetes.io/docs/tasks/tools/) to talk to your cluster.
3.  **Google Cloud SDK**: [Installed and initialized](https://cloud.google.com/sdk/docs/install).
4.  **A GCP service account** with the `roles/storage.admin` role and a JSON key.

## Setup & Deployment

1.  **Authenticate Locally** (only needed to generate a service account key):
    ```bash
    gcloud auth application-default login
    gcloud config set project your-project-id
    ```

2.  **Create the GCP credentials secret** in the cluster:
    ```bash
    # Base64-encode your service account JSON key
    CREDS=$(base64 -w0 /path/to/service-account-key.json)

    # Create the secret consumed by the ProviderConfig
    kubectl create secret generic gcp-creds \
      --namespace crossplane-system \
      --from-literal=creds="$CREDS"
    ```
    > Alternatively, edit `provider/credentials-secret.yaml` with the base64-encoded key and run `kubectl apply -f provider/credentials-secret.yaml`.

3.  **Install the GCP Storage Provider**:
    ```bash
    kubectl apply -f provider/provider.yaml

    # Wait until the provider is healthy
    kubectl wait --for=condition=Healthy provider/upbound-provider-gcp-storage --timeout=300s
    ```

4.  **Configure the ProviderConfig**:
    Edit `provider/provider-config.yaml` and set your `projectID`, then apply:
    ```bash
    kubectl apply -f provider/provider-config.yaml
    ```

5.  **Deploy the Composition** (XRD + Composition):
    ```bash
    kubectl apply -f composition/xrd.yaml
    kubectl apply -f composition/composition.yaml
    ```

6.  **Create a claim** (this creates the bucket):
    ```yaml
    apiVersion: storage.gcp.example.org/v1alpha1
    kind: CloudStorageBucketClaim
    metadata:
      name: my-assets
      namespace: default
    spec:
      projectId: your-project-id
      location: us-central1
      storageClass: STANDARD
      forceDestroy: true
      uniformBucketLevelAccess: true
    ```
    > Edit `composition/claim.yaml` first and replace the `PROJECT_ID`, `LOCATION`,
    > `CLAIM_NAME`, and `CLAIM_NAMESPACE` placeholders (or use the example above),
    > then apply it:
    ```bash
    kubectl apply -f composition/claim.yaml
    ```

7.  **Outputs**:
    Wait for the claim to become `Ready` and read the outputs from the claim status:
    ```bash
    kubectl wait --for=condition=Ready \
      cloudstoragebucketclaims.storage.gcp.example.org/my-assets \
      --namespace default --timeout=300s

    kubectl get cloudstoragebucketclaims.storage.gcp.example.org/my-assets \
      --namespace default \
      -o jsonpath='Bucket: {.status.bucketName}{"\n"}URL: {.status.bucketUrl}{"\n"}SelfLink: {.status.bucketSelfLink}{"\n"}'
    ```

### Alternative: Direct Managed Resource

Prefer not to use Compositions? Apply the managed resource directly (no XRD/Composition needed):

```bash
kubectl apply -f examples/bucket.yaml   # edit it first (project + unique name)
```

## Usage as a Composition

Reference this project as a Crossplane Composition in your own cluster. Since this repo ships the XRD and Composition, any cluster where the GCP Storage provider is installed can consume the claim directly:

```yaml
apiVersion: storage.gcp.example.org/v1alpha1
kind: CloudStorageBucketClaim
metadata:
  name: my-app-assets
  namespace: my-app
spec:
  projectId: my-project-id
  location: us-central1
```

Then reference the created bucket from other workloads, for example by reading the claim status:

```bash
kubectl get cloudstoragebucketclaims.storage.gcp.example.org/my-app-assets \
  --namespace my-app \
  -o jsonpath='{.status.bucketUrl}'
```

Or pass the bucket URL to an application as an environment variable (e.g. using a tool like [external-secrets](https://external-secrets.io) or a Kubernetes controller that syncs claim statuses into ConfigMaps/Secrets).

## Parameters

| Parameter | Description | Type | Default |
|-----------|-------------|------|---------|
| `projectId` | GCP project ID | `string` | (required) |
| `location` | GCP region (free tier: us-west1, us-central1, us-east1) | `string` | `"us-central1"` |
| `storageClass` | Storage class of the bucket | `string` | `"STANDARD"` |
| `forceDestroy` | Delete all objects when destroying the bucket | `boolean` | `true` |
| `uniformBucketLevelAccess` | Enables uniform bucket-level access | `boolean` | `true` |

## Outputs

| Output | Description |
|--------|-------------|
| `bucketName` | Name of the created bucket |
| `bucketUrl` | Base URL of the bucket |
| `bucketSelfLink` | URI of the created resource |

## Resources Created

- `Provider` – `upbound/provider-gcp-storage` Crossplane provider package
- `ProviderConfig` – `gcp-provider-config` (GCP credentials + project)
- `CompositeResourceDefinition` – `cloudstoragebuckets.storage.gcp.example.org`
- `Composition` – `cloudstoragebuckets.storage.gcp.example.org`
- `Bucket` – `storage.gcp.upbound.io/v1beta2` managed resource (GCS bucket)

## CI/CD Setup (GitHub Actions)

### Prerequisites
1.  **Install Crossplane** on a cluster reachable from GitHub Actions.
2.  **Create a GCP service account** with `roles/storage.admin` and generate a JSON key:
    - GCP Console → IAM & Admin → Service Accounts → Create Service Account
    - Grant `Storage Admin` (or `roles/storage.admin`)
    - Keys → Add Key → Create New Key → JSON
    - Copy the entire JSON file contents

3.  **Add GitHub secrets**:

    | Secret Name | Value |
    |---|---|
    | `GCP_SA_KEY` | Full JSON key from step 2 |
    | `KUBECONFIG` | Base64-encoded kubeconfig of the Crossplane cluster (`kubectl config view --minify --raw \| base64 -w0`) |

4.  **Run the workflow**:
    - **Apply**: Go to Actions → **CD - GCP Cloud Storage (Apply)** → fill in all inputs
    - **Destroy**: Go to Actions → **CD - GCP Cloud Storage (Destroy)** → fill in the claim name/namespace

## Destroy

To delete the bucket and all associated resources:

```bash
# Delete the claim -> deletes the composite and the GCS bucket
kubectl delete cloudstoragebucketclaims.storage.gcp.example.org/my-assets \
  --namespace default

# Optional: uninstall the provider and its credentials
kubectl delete -f provider/provider.yaml
kubectl delete -f provider/provider-config.yaml
kubectl delete secret gcp-creds --namespace crossplane-system
```