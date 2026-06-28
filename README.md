# ⚡ AWS SAM CLI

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
