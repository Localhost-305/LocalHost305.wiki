# Deploy
### Cenário de produção
Nosso cenário de produção é um ambiente para aplicações, onde vai estar rodando os arquivos executáveis. E tem outro ambiente onde está o banco de dados. Ambos os ambientes são em Windows. Para aplicações temos 3 VMs (virtual machines), uma para o projeto em Java (backend), outra para o React (para o frontend) e o Python (para o ETL).

### Para o deploy estamos utilizando essas ferramentas:
**GitHub Action:** O GitHub Actions está rodando alguns testes antes do deploy, após todas essas validações o Action cria um arquivo executável (.jar, .tsx, .py, ...).

**GitHub Runner:** O GitHub Runner vai conectar à VM (virtual machine) como o GitHub Actions, facilitando o processo de deploy.

### Exemplo de como está o ambiente de produção
![image](https://github.com/user-attachments/assets/0c7fee0b-ec5b-477e-a00a-26f0aed604c1)
