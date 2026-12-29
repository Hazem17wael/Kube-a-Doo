# Kube-a-Doo

Kube-a-Doo is a browser console for Kubernetes. It starts with a demo cluster so you can try it immediately.

## Run with Docker

Install and start Docker. The published image is for `linux/amd64`. You can pull it without signing in to GitHub.

```sh
docker pull ghcr.io/hazem17wael/kube-a-doo:0.1.5
docker run --init --rm --name kube-a-doo \
  -p 127.0.0.1:4173:4173 \
  -v kube-a-doo-data:/data \
  ghcr.io/hazem17wael/kube-a-doo:0.1.5
```

Open the access link printed in your terminal. To connect to your own Kubernetes cluster, import its kubeconfig from the console. The Docker volume keeps your imported connections across restarts.
