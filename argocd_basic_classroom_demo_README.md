# Argo CD Basic Classroom Demo: Deploy NGINX from GitHub

A simple 15–25 minute demonstration of GitOps. Students will install Argo CD, connect a public GitHub repository, deploy NGINX, and change the replica count in Git to see Argo CD synchronize Kubernetes.

## Prerequisites

- A working Kubernetes cluster (Minikube, Kind, or cloud Kubernetes).
- `kubectl` configured for that cluster.
- Git installed and a GitHub account.
- Internet access.

Check the cluster:

```bash
kubectl get nodes
```

The node should be `Ready`.

## 1. Install Argo CD

```bash
kubectl create namespace argocd

kubectl apply -n argocd \
  -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml

kubectl get pods -n argocd -w
```

Wait for the Argo CD Pods to become `Running` and ready. Press `Ctrl+C` to stop watching.

## 2. Open the Argo CD UI

In one terminal, run:

```bash
kubectl port-forward svc/argocd-server -n argocd 8080:443
```

Keep this terminal open. Browse to:

```text
https://localhost:8080
```

In a second terminal, get the initial password:

```bash
kubectl -n argocd get secret argocd-initial-admin-secret \
  -o jsonpath="{.data.password}" | base64 -d
echo
```

Log in with username `admin` and the password printed by the command. Change the initial password after first login. Do not expose the UI publicly or share admin credentials.

## 3. Create a GitHub repository

1. Go to [GitHub – New repository](https://github.com/new).
2. Create a repository named `argocd-demo`.
3. Make it **Public** for this simple demo, so no repository credentials are needed.
4. Do not initialize it with a README if you plan to use the commands below.

Copy its HTTPS URL, for example:

```text
https://github.com/YOUR_USERNAME/argocd-demo.git
```

## 4. Create the Kubernetes Deployment YAML

On your computer:

```bash
mkdir argocd-demo
cd argocd-demo
nano deployment.yaml
```

Paste and save:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: nginx
spec:
  replicas: 2
  selector:
    matchLabels:
      app: nginx
  template:
    metadata:
      labels:
        app: nginx
    spec:
      containers:
        - name: nginx
          image: nginx:1.25
          ports:
            - containerPort: 80
```

Explain to students:
- `kind: Deployment` creates a Kubernetes Deployment.
- `replicas: 2` asks Kubernetes to run two Pods.
- `selector` matches the Pods using the `app: nginx` label.
- `image` specifies the NGINX container image.

This demo needs only a Deployment; a Service is not required to show synchronization.

## 5. Push the YAML to GitHub

Run these commands from inside `argocd-demo`. Replace the URL with your repository URL.

```bash
git init
git add deployment.yaml
git commit -m "Add nginx deployment"
git branch -M main
git remote add origin https://github.com/YOUR_USERNAME/argocd-demo.git
git push -u origin main
```

If Git asks for your identity, configure it:

```bash
git config --global user.name "Your Name"
git config --global user.email "you@example.com"
```

Refresh GitHub and confirm `deployment.yaml` is visible in the repository root.

## 6. Connect the repository in Argo CD

In the Argo CD UI:

1. Open **Settings** → **Repositories**.
2. Click **Connect Repo** (wording may vary by version).
3. Choose HTTPS.
4. Enter the repository URL, e.g. `https://github.com/YOUR_USERNAME/argocd-demo.git`.
5. For this public repository, leave credentials empty if the UI allows anonymous access.
6. Connect and confirm the repository connection succeeds.

For private repositories, configure suitable credentials. Never commit tokens or passwords into Git.

## 7. Create an Argo CD Application

In the Argo CD UI:

1. Open **Applications** and click **New App**.
2. Enter these values:

| Field | Value |
|---|---|
| Application Name | `nginx-demo` |
| Project | `default` |
| Sync Policy | `Automatic` |
| Repository URL | Your `argocd-demo` GitHub URL |
| Revision | `main` |
| Path | `.` |
| Cluster | `https://kubernetes.default.svc` |
| Namespace | `default` |

3. Click **Create**.

`main` is the branch to follow. `.` means the repository root, where `deployment.yaml` is stored. The cluster URL points to the cluster where Argo CD is running. Automatic sync allows Argo CD to apply detected Git changes without a manual Sync click.

If the UI offers prune or self-heal options, leave them disabled for this basic demo; they are not needed for the replica-count demonstration.

## 8. Verify the first deployment

Open `nginx-demo` in the Argo CD UI. It should become:

- Sync status: `Synced`
- Health status: `Healthy`

Verify from the terminal:

```bash
kubectl get deployment nginx
kubectl get pods
```

You should see the NGINX Deployment and two Pods. Pod names will differ.

## 9. Demonstrate GitOps: change replicas from 2 to 3

This is the key classroom moment.

Edit `deployment.yaml` and change:

```yaml
replicas: 2
```

to:

```yaml
replicas: 3
```

Save and push:

```bash
git add deployment.yaml
git commit -m "Increase nginx replicas to three"
git push
```

Return to the Argo CD UI. Argo CD detects the change and automatically synchronizes the Deployment because Automatic sync was selected.

Verify:

```bash
kubectl get deployment nginx
kubectl get pods
```

After the rollout completes, the Deployment should show three desired and available replicas.

**Tell students:** “We changed only the YAML in Git. We did not run `kubectl apply` for the update. Argo CD detected the Git change and synchronized Kubernetes to match the desired configuration. This is GitOps.”

## 10. Troubleshooting

| Problem | What to check |
|---|---|
| Node is not Ready | `kubectl get nodes`; check your cluster. |
| Argo CD Pods are not ready | `kubectl get pods -n argocd` |
| UI does not open | Make sure the port-forward terminal is still running. |
| Repository connection fails | Check the HTTPS URL and repository visibility. |
| Application is OutOfSync | Check branch `main`, path `.`, and YAML syntax. |
| NGINX Pod is not running | `kubectl describe pod POD_NAME` |
| Replica change is not applied | Confirm the Git push succeeded and Automatic sync is enabled. |

## 11. Clean up

Delete the demo Deployment:

```bash
kubectl delete deployment nginx
```

If the cluster is dedicated to this demo and no other applications use Argo CD, remove Argo CD:

```bash
kubectl delete namespace argocd
```

Deleting the `argocd` namespace removes Argo CD and its namespaced resources. Do not do this on a shared cluster without checking with its owner.

## The takeaway

```text
Change deployment.yaml
        |
        v
Push change to GitHub
        |
        v
Argo CD detects the change
        |
        v
Argo CD synchronizes Kubernetes
        |
        v
Kubernetes runs 3 NGINX Pods
```

**Remember:** Git contains the desired configuration. Argo CD monitors that configuration and synchronizes Kubernetes with it.
