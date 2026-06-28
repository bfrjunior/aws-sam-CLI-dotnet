# ⚡ SAM Hello World - AWS SAM CLI para .NET Developers

Lambda + API Gateway deployados com AWS SAM CLI.

---

## 🎯 Objetivo

Aprender o workflow do AWS SAM CLI para criar, deployar e destruir aplicações serverless sem precisar configurar manualmente no console AWS.

---

## 🏗️ Arquitetura

```
HTTP GET /hello → API Gateway → Lambda (.NET 8) → {"message": "hello world"}
```

**Recursos criados pelo SAM:**
- Lambda Function
- API Gateway (REST)
- IAM Role para execução
- CloudWatch Log Group

---

## 📁 Estrutura

```
HelloWorld/
├── template.yaml           # Define recursos AWS (Lambda + API Gateway)
├── samconfig.toml          # Configurações salvas do deploy
└── src/HelloWorld/
    ├── Function.cs         # Handler do Lambda
    └── aws-lambda-tools-defaults.json
```

---

## 🚀 Comandos

```bash
# 1. Inicializar novo projeto SAM
sam init

# 2. Compilar e empacotar
sam build

# 3. Deploy guiado (primeira vez)
sam deploy --guided

# 4. Redeploy
sam deploy --stack-name HelloWorld

# 5. Destruir stack
sam delete --stack-name HelloWorld
```

---

## 📄 template.yaml

O coração do SAM — define os recursos em YAML:

```yaml
Resources:
  HelloWorldFunction:
    Type: AWS::Serverless::Function
    Properties:
      CodeUri: ./src/HelloWorld/
      Handler: HelloWorld::HelloWorld.Function::FunctionHandler
      Runtime: dotnet8
      Events:
        HelloWorld:
          Type: Api
          Properties:
            Path: /hello
            Method: get
```

---

## 🔑 Pontos-Chave

### SAM vs outras ferramentas IaC
| | SAM | CDK | Terraform |
|---|---|---|---|
| Foco | Serverless | Qualquer AWS | Multi-cloud |
| Template | YAML | C# | HCL |
| Base | CloudFormation | CloudFormation | Própria |

### Workflow
1. `sam init` — gera projeto a partir de templates
2. `sam build` — executa `dotnet publish` + zipа
3. `sam deploy` — faz upload para S3 + CloudFormation cria recursos
4. `sam delete` — destrói toda a stack

### `sam deploy --guided`
Na primeira vez, salva as configurações em `samconfig.toml`. Nas próximas, usa `sam deploy --stack-name <nome>`.

---

## 🛠️ Tecnologias

- **.NET 8** - Runtime do Lambda
- **AWS SAM CLI** - Deploy serverless
- **AWS CloudFormation** - Orquestração de recursos
- **Amazon API Gateway** - Endpoint HTTP
- **AWS Lambda** - Compute serverless

---

## 📚 Aprendizados

✅ Instalar e usar o AWS SAM CLI  
✅ Criar projeto serverless com `sam init`  
✅ Entender o `template.yaml`  
✅ Build e deploy com `sam build` e `sam deploy`  
✅ Testar API Gateway gerado pelo SAM  
✅ Destruir recursos com `sam delete`
