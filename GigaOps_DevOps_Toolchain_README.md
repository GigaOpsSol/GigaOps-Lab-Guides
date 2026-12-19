# GigaOps DevOps Toolchain – Installation Guide

![Platform](https://img.shields.io/badge/platform-Ubuntu%2022.04%20%2F%2024.04-blue)
![Architecture](https://img.shields.io/badge/architecture-amd64%20%7C%20arm64-brightgreen)
![Purpose](https://img.shields.io/badge/purpose-DevOps%20Training-orange)

A student-friendly installation reference for the core DevOps, container, Kubernetes and AWS command-line tools used in GigaOps labs.

The commands are designed to be copied and executed directly on Ubuntu training nodes. Wherever possible, installers resolve the **latest stable release at execution time** instead of hard-coding a version number.

---

## 1. Supported environment

This guide targets:

- Ubuntu Server 22.04 LTS or 24.04 LTS
- Linux `amd64` / `x86_64` or `arm64` / `aarch64`
- A user with `sudo` privileges
- Internet access to the vendors' package repositories and release sites

Check your OS and architecture:

```bash
cat /etc/os-release
uname -m
dpkg --print-architecture
```

> **Important:** These are Ubuntu/Debian installation commands. Do not copy them unchanged to RHEL, Rocky Linux, Amazon Linux or Windows. Use the vendor's RPM instructions for those systems.



Run first:

```bash
sudo apt update && sudo apt upgrade -y
```

Install common packages used by the later installation commands and labs:

```bash
sudo apt install -y ca-certificates curl wget gnupg lsb-release apt-transport-https software-properties-common unzip tar gzip jq git vim nano tree make python3 python3-pip openssl netcat-openbsd dnsutils iproute2 iputils-ping traceroute bash-completion
```

Verify:

```bash
git --version && curl --version | head -1 && jq --version && python3 --version
```

## 2. SSH key pairs for GitHub, GitLab and Linux servers

Before installing and using the DevOps tools, configure SSH key-based authentication. SSH keys are commonly used for Git operations with GitHub/GitLab and for passwordless administration of Linux lab servers.

### 1. Create the SSH directory

```bash
mkdir -p ~/.ssh && chmod 700 ~/.ssh
```

The `.ssh` directory should be accessible only by its owner.

### 2. Generate SSH key pairs

**Recommended: Ed25519**

Create separate keys for GitHub and GitLab:

```bash
ssh-keygen -t ed25519 -f ~/.ssh/github -N ""
```

```bash
ssh-keygen -t ed25519 -f ~/.ssh/gitlab -N ""
```

`-N ""` creates the private key without a passphrase. This is convenient for unattended training labs and CI tasks, but the private key must be protected carefully.

**Alternative: RSA (4096-bit)**

Use RSA only when a system or older SSH implementation requires it:

```bash
ssh-keygen -t rsa -b 4096 -f ~/.ssh/github_rsa -N ""
```

```bash
ssh-keygen -t rsa -b 4096 -f ~/.ssh/gitlab_rsa -N ""
```

Choose the Ed25519 pair or the RSA pair for each host in the SSH configuration below. Do not overwrite an existing private key unless you intend to replace it.

### 3. Understand the generated files

For example, the GitHub Ed25519 key pair creates:

| File | Purpose |
|---|---|
| `~/.ssh/github` | Private key – keep secret; never upload or share it |
| `~/.ssh/github.pub` | Public key – add this to GitHub |
| `~/.ssh/gitlab` | Private key – keep secret; never upload or share it |
| `~/.ssh/gitlab.pub` | Public key – add this to GitLab |

Display a public key so it can be copied to the relevant Git hosting account:

```bash
cat ~/.ssh/github.pub
cat ~/.ssh/gitlab.pub
```

Add the public keys in the web interfaces:

- **GitHub account key:** GitHub → Settings → SSH and GPG keys → New SSH key. For a repository-specific deploy key, use that repository's Settings → Deploy keys instead.
- **GitLab account key:** GitLab → Preferences / Edit profile → SSH Keys.

Only upload the `.pub` file contents. Never upload the private key.

### 4. Set correct SSH permissions

For the Ed25519 key pair shown above:

```bash
chmod 700 ~/.ssh
chmod 600 ~/.ssh/github ~/.ssh/gitlab
chmod 644 ~/.ssh/github.pub ~/.ssh/gitlab.pub
```

For RSA keys, apply the same permissions to the RSA files:

```bash
chmod 600 ~/.ssh/github_rsa ~/.ssh/gitlab_rsa
chmod 644 ~/.ssh/github_rsa.pub ~/.ssh/gitlab_rsa.pub
```

Recommended permissions:

| Path | Permission | Reason |
|---|---:|---|
| `~/.ssh/` | `700` | Only the owner can access the directory |
| Private key | `600` | Only the owner can read/write it |
| Public key (`.pub`) | `644` | Public key can be readable |
| `~/.ssh/config` | `600` | SSH configuration is private to the owner |

### 5. Configure SSH to select the correct key for GitHub and GitLab

Create or edit the SSH configuration file:

```bash
vi ~/.ssh/config
```

For the Ed25519 keys:

```sshconfig
Host github.com
    HostName github.com
    User git
    IdentityFile ~/.ssh/github
    IdentitiesOnly yes

Host gitlab.com
    HostName gitlab.com
    User git
    IdentityFile ~/.ssh/gitlab
    IdentitiesOnly yes
```

Save the file and set its permissions:

```bash
chmod 600 ~/.ssh/config
```

If you generated RSA keys instead, change the two `IdentityFile` paths to `~/.ssh/github_rsa` and `~/.ssh/gitlab_rsa`.

`IdentitiesOnly yes` tells SSH to use the configured identity for that host instead of offering unrelated keys from the SSH agent or default key locations.

### 6. Test GitHub and GitLab SSH authentication

```bash
ssh -T git@github.com
```

```bash
ssh -T git@gitlab.com
```

The first connection may ask you to confirm the host's authenticity. Verify the host fingerprint against the provider's published SSH host fingerprints before accepting it.

A successful authentication message confirms that the server accepted the key. GitHub and GitLab do not provide an interactive shell, so a message saying that shell access is not provided is normal.

### 7. Clone repositories using SSH

GitHub:

```bash
git clone git@github.com:ORGANIZATION/REPOSITORY.git
```

GitLab:

```bash
git clone git@gitlab.com:GROUP/REPOSITORY.git
```

Replace the organization/group and repository names with the actual values.

### 8. Copy a public key to a Linux server with ssh-copy-id

`ssh-copy-id` copies a **public key** to a remote Linux user's `~/.ssh/authorized_keys` file. It does not copy the private key.

Example using a dedicated key:

```bash
ssh-copy-id -i ~/.ssh/github.pub USERNAME@SERVER_IP
```

Or use a conventional default key:

```bash
ssh-copy-id -i ~/.ssh/id_ed25519.pub USERNAME@SERVER_IP
```

Test passwordless login:

```bash
ssh -i ~/.ssh/github USERNAME@SERVER_IP
```

Use the matching private key for the public key you copied. The remote Linux server must allow SSH access, and you need an initial authentication method (for example, the user's password or an already authorized key) for `ssh-copy-id` to install the new key.

> **Important distinction:** Do not use `ssh-copy-id` with `github.com` or `gitlab.com`. Those services do not provide normal user shell accounts. Add the public key through their web settings as described above. Use `ssh-copy-id` for Linux servers that you administer.

### 9. SSH troubleshooting

Check key fingerprints:

```bash
ssh-keygen -lf ~/.ssh/github.pub
ssh-keygen -lf ~/.ssh/gitlab.pub
```

Run SSH in verbose mode to see which key is offered:

```bash
ssh -vT git@github.com
```

```bash
ssh -vT git@gitlab.com
```

Check effective SSH configuration:

```bash
ssh -G github.com | grep -E '^(user|hostname|identityfile|identitiesonly) '
ssh -G gitlab.com | grep -E '^(user|hostname|identityfile|identitiesonly) '
```

Common causes of `Permission denied (publickey)`:

- The public key has not been added to the correct GitHub/GitLab account or repository deploy-key settings.
- SSH is using a different private key than the one that matches the uploaded public key.
- The private key or `.ssh` directory has overly permissive permissions.
- The Git remote URL uses HTTPS instead of SSH, or points to the wrong repository.
- The account does not have permission to access the repository.

> **Security warning:** A private key created without a passphrase is unencrypted. Use it only where the convenience is justified, restrict its file permissions, protect the host, and use separate keys for different services or automation identities. Never commit private keys to Git.

---

## 3. GitHub CLI (`gh`) – Recommended

Git is the source-control client. GitHub CLI (`gh`) is an additional tool for working with GitHub repositories, pull requests, issues and authentication from the terminal.

Install the official GitHub CLI apt repository and package:

```bash
(type -p wget >/dev/null || (sudo apt update && sudo apt install -y wget)) && sudo mkdir -p -m 755 /etc/apt/keyrings && wget -qnv -O /tmp/githubcli-archive-keyring.gpg https://cli.github.com/packages/githubcli-archive-keyring.gpg && sudo install -m 0644 /tmp/githubcli-archive-keyring.gpg /etc/apt/keyrings/githubcli-archive-keyring.gpg && sudo mkdir -p -m 755 /etc/apt/sources.list.d && echo "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/githubcli-archive-keyring.gpg] https://cli.github.com/packages stable main" | sudo tee /etc/apt/sources.list.d/github-cli.list >/dev/null && sudo apt update && sudo apt install -y gh
```

Verify and authenticate when required:

```bash
gh --version
gh auth login
```

`gh auth login` is interactive. Authenticate with your own GitHub account; never share your token.

---

## 4. Docker Engine

Docker Engine installs the Docker daemon, Docker CLI, containerd, Buildx and the Docker Compose plugin.

For classroom and development nodes, Docker provides a convenience installer that installs the latest stable release:

```bash
curl -fsSL https://get.docker.com | sudo sh
```

Enable and start Docker:

```bash
sudo systemctl enable --now docker
```

Verify:

```bash
docker --version && docker compose version && sudo docker run --rm hello-world
```

### Optional: Run Docker without `sudo`

```bash
sudo usermod -aG docker "$USER"
```

Log out and log in again (or start a new login session) before testing:

```bash
docker ps
```

> **Security warning:** Membership in the `docker` group grants root-equivalent control of the host. Use it only for trusted lab users. On production systems, follow Docker's repository-based installation and security guidance rather than blindly using a convenience script.

Official instructions: https://docs.docker.com/engine/install/ubuntu/

---

## 5. Podman

Podman is a daemonless container engine. On Ubuntu, install the package maintained in the Ubuntu repositories:

```bash
sudo apt update && sudo apt install -y podman
```

Verify:

```bash
podman --version && podman info
```

Run a test container:

```bash
podman run --rm docker.io/library/hello-world
```

> **Docker and Podman can coexist.** Do not install the `podman-docker` compatibility package on a host where you want the Docker CLI to remain the real Docker CLI; that package can provide a Docker-compatible command that redirects `docker` to Podman. The Ubuntu repository may not publish the newest upstream Podman release immediately; it provides the distribution-supported package.

Official instructions: https://podman.io/docs/installation

---

## 6. kubectl

`kubectl` is the Kubernetes command-line client. The command below downloads the current stable release for the node's architecture.

```bash
ARCH=$(dpkg --print-architecture) && VERSION=$(curl -fsSL https://dl.k8s.io/release/stable.txt) && curl -fsSLo /tmp/kubectl "https://dl.k8s.io/release/${VERSION}/bin/linux/${ARCH}/kubectl" && sudo install -o root -g root -m 0755 /tmp/kubectl /usr/local/bin/kubectl && rm -f /tmp/kubectl
```

Verify:

```bash
kubectl version --client
```

> **EKS compatibility:** Do not blindly use the newest kubectl if your EKS cluster is older. Kubernetes supports kubectl within one minor version of the API server. For EKS, install a kubectl version within one minor version of the cluster version. See the Kubernetes version-skew policy: https://kubernetes.io/releases/version-skew-policy/

---

## 7. Helm

Helm is the package manager for Kubernetes. The official Helm 4 installer resolves and installs the latest Helm 4 release.

```bash
curl -fsSL https://raw.githubusercontent.com/helm/helm/main/scripts/get-helm-4 | sudo bash
```

Verify:

```bash
helm version
```

Official instructions: https://helm.sh/docs/intro/install/

---

## 8. Argo CD CLI

The `argocd` command is the Argo CD CLI. The command below downloads the latest stable CLI release and selects the binary for `amd64` or `arm64`.

```bash
ARCH=$(uname -m | sed 's/x86_64/amd64/;s/aarch64/arm64/') && VERSION=$(curl -fsSL https://raw.githubusercontent.com/argoproj/argo-cd/stable/VERSION) && curl -fsSLo /tmp/argocd "https://github.com/argoproj/argo-cd/releases/download/v${VERSION}/argocd-linux-${ARCH}" && sudo install -m 0755 /tmp/argocd /usr/local/bin/argocd && rm -f /tmp/argocd
```

Verify:

```bash
argocd version --client
```

> **Important:** This installs only the Argo CD CLI on the Linux node. It does not install the Argo CD server in Kubernetes.

### Optional: Install the Argo CD server into a Kubernetes cluster

Run only after `kubectl` is configured to point to the intended cluster:

```bash
kubectl create namespace argocd
```

```bash
kubectl apply --server-side --force-conflicts -n argocd -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml
```

Verify:

```bash
kubectl get pods -n argocd
```

For production, pin a reviewed Argo CD release rather than tracking the moving `stable` manifest URL.

CLI instructions: https://argo-cd.readthedocs.io/en/stable/cli_installation/  
Server installation: https://argo-cd.readthedocs.io/en/stable/getting_started/

---

## 9. AWS CLI version 2

AWS CLI is used to manage AWS services, authenticate to AWS and generate EKS authentication tokens.

The official installer supports Linux x86-64 and ARM64. This command installs AWS CLI v2 system-wide:

```bash
curl -fsSL https://awscli.amazonaws.com/v2/install.sh | sudo bash -s -- --system
```

Verify:

```bash
aws --version
```

Check the active AWS identity:

```bash
aws sts get-caller-identity
```

### AWS authentication

For an EC2 instance, prefer an attached IAM instance profile with least-privilege permissions. For a developer workstation, prefer IAM Identity Center / AWS SSO:

```bash
aws configure sso
```

Do not hard-code access keys in scripts, Git repositories, Dockerfiles or shell history.

Official instructions: https://docs.aws.amazon.com/cli/latest/userguide/getting-started-install.html

---

## 10. eksctl

`eksctl` is the official command-line utility for creating and managing Amazon EKS clusters. The command below downloads the latest official release and verifies its SHA-256 checksum before installation.

```bash
ARCH=$(uname -m | sed 's/x86_64/amd64/;s/aarch64/arm64/') && PLATFORM="$(uname -s)_${ARCH}" && curl -fsSLO "https://github.com/eksctl-io/eksctl/releases/latest/download/eksctl_${PLATFORM}.tar.gz" && curl -fsSL "https://github.com/eksctl-io/eksctl/releases/latest/download/eksctl_checksums.txt" | grep "${PLATFORM}.tar.gz" | sha256sum --check && tar -xzf "eksctl_${PLATFORM}.tar.gz" -C /tmp && sudo install -m 0755 /tmp/eksctl /usr/local/bin/eksctl && rm -f "eksctl_${PLATFORM}.tar.gz" /tmp/eksctl
```

Verify:

```bash
eksctl version
```

Check EKS clusters in a region:

```bash
eksctl get clusters --region us-east-1
```

Official instructions: https://docs.aws.amazon.com/eks/latest/eksctl/installation.html

---

## 11. Terraform – Recommended for Infrastructure as Code

Install Terraform from HashiCorp's official apt repository:

```bash
wget -O- https://apt.releases.hashicorp.com/gpg | sudo gpg --dearmor -o /usr/share/keyrings/hashicorp-archive-keyring.gpg && echo "deb [arch=$(dpkg --print-architecture) signed-by=/usr/share/keyrings/hashicorp-archive-keyring.gpg] https://apt.releases.hashicorp.com $(grep -oP '(?<=UBUNTU_CODENAME=).*' /etc/os-release || lsb_release -cs) main" | sudo tee /etc/apt/sources.list.d/hashicorp.list >/dev/null && sudo apt update && sudo apt install -y terraform
```

Verify:

```bash
terraform version
```

Official instructions: https://developer.hashicorp.com/terraform/install

---

## 12. Ansible – Recommended for Configuration Management

Install the Ansible package available through the Ubuntu repositories:

```bash
sudo apt update && sudo apt install -y ansible
```

Verify:

```bash
ansible --version
ansible-playbook --version
```

> Ubuntu's package repository controls the installed Ansible version. If a course specifically requires the latest upstream `ansible-core` release or a particular collection version, use a Python virtual environment and pin the versions required by that lab.

Official documentation: https://docs.ansible.com/

---

## 13. Trivy – Container and IaC Security Scanner

Install Trivy from Aqua Security's official Debian/Ubuntu repository:

```bash
sudo apt-get install -y wget gnupg && wget -qO- https://aquasecurity.github.io/trivy-repo/deb/public.key | gpg --dearmor | sudo tee /usr/share/keyrings/trivy.gpg >/dev/null && echo "deb [signed-by=/usr/share/keyrings/trivy.gpg] https://aquasecurity.github.io/trivy-repo/deb generic main" | sudo tee /etc/apt/sources.list.d/trivy.list >/dev/null && sudo apt-get update && sudo apt-get install -y trivy
```

Verify and scan an image:

```bash
trivy --version
trivy image nginx:alpine
```

Official instructions: https://www.trivy.dev/docs/latest/getting-started/installation/

---

## 14. Buildah and Skopeo – Recommended Container Image Tools

Buildah builds OCI/container images. Skopeo inspects, copies and synchronizes images between registries.

```bash
sudo apt update && sudo apt install -y buildah skopeo
```

Verify:

```bash
buildah --version && skopeo --version
```

These are optional if the labs use Docker or Podman exclusively.

---

## 15. yq – YAML Processor

`yq` is useful for reading and modifying Kubernetes YAML files from the command line. This installs the latest upstream binary for `amd64` or `arm64`.

```bash
ARCH=$(uname -m | sed 's/x86_64/amd64/;s/aarch64/arm64/') && sudo curl -fsSL "https://github.com/mikefarah/yq/releases/latest/download/yq_linux_${ARCH}" -o /usr/local/bin/yq && sudo chmod 0755 /usr/local/bin/yq
```

Verify:

```bash
yq --version
```

Official project: https://github.com/mikefarah/yq

---

## 16. Kustomize – No Separate Installation Required

For most Kubernetes labs, a separate Kustomize binary is unnecessary because `kubectl` includes Kustomize functionality.

Verify:

```bash
kubectl kustomize --help
```

Build a Kustomize directory:

```bash
kubectl kustomize ./k8s/overlays/dev
```

Apply it:

```bash
kubectl apply -k ./k8s/overlays/dev
```

---

## 17. Useful Kubernetes Context Commands

These commands are useful after AWS CLI, kubectl and eksctl are installed.

List kubeconfig contexts:

```bash
kubectl config get-contexts
```

Show the active context:

```bash
kubectl config current-context
```

Connect kubectl to an existing EKS cluster:

```bash
aws eks update-kubeconfig --region us-east-1 --name CLUSTER_NAME
```

Verify cluster access:

```bash
kubectl get nodes
kubectl get namespaces
```

Show the EKS token helper provided by AWS CLI:

```bash
aws eks get-token --cluster-name CLUSTER_NAME --region us-east-1
```

> You normally do not need to install `aws-iam-authenticator` separately when using a current AWS CLI v2; `aws eks get-token` is provided by AWS CLI.

---

## 18. Optional Tool Recommendations

Consider adding these tools if they are included in the course:

| Tool | Why it is useful | Priority |
|---|---|---|
| GitHub CLI (`gh`) | GitHub repository, PR and workflow operations | Recommended |
| Terraform | AWS and infrastructure provisioning | Recommended |
| Ansible | Configuration management and automation | Recommended |
| Trivy | Container and IaC vulnerability scanning | Recommended |
| Buildah | Build container images without Docker daemon | Optional |
| Skopeo | Copy and inspect container images across registries | Optional |
| yq | Query and update YAML from scripts | Recommended |
| Kustomize | Kubernetes manifest customization; already available through kubectl | Built in |
| k9s | Terminal UI for inspecting Kubernetes resources | Optional |
| stern | Stream logs from multiple Kubernetes pods | Optional |
| kubectx / kubens | Switch Kubernetes contexts and namespaces quickly | Optional |
| Jenkins | CI/CD server; install separately on its own server or node | Course dependent |
| GitLab Runner | Executes GitLab CI jobs | Course dependent |

---

## 19. Final Verification – Check Installed Tools

Run this block after installation:

```bash
echo "===== SYSTEM ====="
lsb_release -a 2>/dev/null || cat /etc/os-release
uname -m

echo "===== SOURCE CONTROL ====="
git --version
gh --version

echo "===== CONTAINERS ====="
docker --version
podman --version
buildah --version
skopeo --version

echo "===== KUBERNETES ====="
kubectl version --client
helm version
argocd version --client
kubectl kustomize --help >/dev/null && echo "Kustomize: available through kubectl"

echo "===== AWS ====="
aws --version
eksctl version

echo "===== INFRASTRUCTURE / AUTOMATION ====="
terraform version
ansible --version

echo "===== SECURITY / YAML ====="
trivy --version
yq --version
jq --version
```

A command that reports `command not found` has not been installed successfully or is not available in the current user's `PATH`.

---

## 20. Important Notes for Students

1. **Use the correct user:** Install system-wide tools with `sudo`. Do not mix root and normal-user kubeconfig or AWS configuration unintentionally.
2. **Docker and Podman:** They can coexist. Avoid `podman-docker` if you intend to use the Docker CLI.
3. **kubectl compatibility:** Match kubectl to the EKS/Kubernetes cluster version; the newest stable client is not always the correct choice for an older cluster.
4. **AWS credentials:** Prefer EC2 instance profiles or AWS IAM Identity Center. Never commit AWS access keys to Git.
5. **Argo CD:** The CLI runs on your Linux node; the Argo CD server runs inside Kubernetes.
6. **Latest is not always best for production:** For classroom nodes, latest stable is convenient. For production, pin and test versions, record them, and upgrade intentionally.
7. **Official sources:** The links in this README point to vendor-maintained installation documentation. Review the instructions when the vendors change their release process.

## 21. Official Documentation

- [Docker Engine – Ubuntu](https://docs.docker.com/engine/install/ubuntu/)
- [Podman Installation](https://podman.io/docs/installation)
- [Kubernetes – Install kubectl](https://kubernetes.io/docs/tasks/tools/install-kubectl-linux/)
- [Helm Installation](https://helm.sh/docs/intro/install/)
- [Argo CD CLI Installation](https://argo-cd.readthedocs.io/en/stable/cli_installation/)
- [Argo CD Server Installation](https://argo-cd.readthedocs.io/en/stable/getting_started/)
- [AWS CLI v2 Installation](https://docs.aws.amazon.com/cli/latest/userguide/getting-started-install.html)
- [eksctl Installation](https://docs.aws.amazon.com/eks/latest/eksctl/installation.html)
- [Terraform Installation](https://developer.hashicorp.com/terraform/install)
- [Ansible Documentation](https://docs.ansible.com/)
- [Trivy Installation](https://www.trivy.dev/docs/latest/getting-started/installation/)
- [GitHub CLI Installation](https://github.com/cli/cli/blob/trunk/docs/install_linux.md)

---

**GigaOps Technologies | DevOps Training**

*Install the tools, verify the versions, and continue with the hands-on labs.*
