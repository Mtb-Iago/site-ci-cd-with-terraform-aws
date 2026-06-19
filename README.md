# CI/CD Pipeline - Deploy Automático na AWS EC2 via GitHub Actions

Este diretório contém os arquivos do site HTML estático e a configuração do workflow do GitHub Actions para realizar o deploy contínuo nas instâncias EC2 gerenciadas via Terraform.

---

## 📁 Estrutura de Arquivos Criada

- [index.html](file:///Users/iagooliveira/Documents/pós-graduação/infra/site-ci-cd/index.html): Site HTML estático com estilo moderno e design responsivo.
- [.github/workflows/deploy.yml](file:///Users/iagooliveira/Documents/pós-graduação/infra/site-ci-cd/.github/workflows/deploy.yml): Workflow do GitHub Actions responsável por transferir os arquivos para os servidores e configurar o Nginx.

---

## 🛠️ Passo a Passo para Deploy

Para que o deploy funcione corretamente, siga as etapas abaixo para configurar a chave SSH nas instâncias e cadastrar as credenciais no GitHub.

### Passo 1: Gerar um par de chaves SSH
No seu terminal local, gere uma nova chave SSH que será usada pelo GitHub Actions para autenticar nas instâncias:
```bash
ssh-keygen -t rsa -b 4096 -f ./deploy_key -N ""
```
Isso gerará dois arquivos:
- `deploy_key` (chave privada)
- `deploy_key.pub` (chave pública)

> [!WARNING]
> Nunca envie a chave privada (`deploy_key`) para o controle de versão (Git)..

### Passo 2: Configurar o Terraform com a Chave Pública
1. Copie o conteúdo da chave pública gerada (`deploy_key.pub`).
2. Abra seu arquivo `terraform.tfvars` em `terraform-aws/` e adicione a variável `ssh_public_key` com o valor da chave pública:
   ```hcl
   ssh_public_key = "ssh-rsa AAAAB3NzaC1yc2EAAAADAQABAAACAQD..."
   ```
3. Aplique as alterações do Terraform na pasta `terraform-aws/`:
   ```bash
   terraform apply
   ```
4. Ao final da execução, o Terraform exibirá os IPs públicos no output `web_public_ips`. Copie esses IPs.

### Passo 3: Configurar os Secrets no seu Repositório GitHub
No repositório do seu projeto no GitHub, vá em **Settings** > **Secrets and variables** > **Actions** > **New repository secret** e crie os seguintes segredos:

| Nome do Secret | Valor do Secret | Descrição |
| :--- | :--- | :--- |
| `EC2_SSH_KEY` | Conteúdo do arquivo `deploy_key` | Chave privada gerada no Passo 1 (certifique-se de copiar as linhas de início e fim da chave). |
| `EC2_USER` | `ec2-user` | O usuário padrão para instâncias Amazon Linux 2023. |
| `EC2_HOSTS` | `IP_DA_INSTANCIA_1,IP_DA_INSTANCIA_2` | Os IPs públicos separados por vírgula obtidos no output do Terraform. |

---

## 🚀 Como Executar o Deploy

1. Inicialize o repositório git na raiz do projeto se ainda não tiver feito:
   ```bash
   git init
   git add .
   git commit -m "feat: setup site and github actions workflow"
   ```
2. Adicione seu repositório remoto no GitHub e envie as alterações:
   ```bash
   git remote add origin <URL_DO_REPOSITORIO_GITHUB>
   git branch -M main
   git push -u origin main
   ```
3. O workflow do GitHub Actions detectará automaticamente alterações na pasta `site-ci-cd` e iniciará o deploy!
4. Você pode monitorar o status do deploy na aba **Actions** no seu repositório do GitHub.
