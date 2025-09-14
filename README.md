# -Implementando-Infraestrutura-Automatizada-com-AWS-CloudFormation
# 🚀 Implementando Infraestrutura Automatizada com AWS CloudFormation

Este projeto faz parte do desafio da **DIO** e tem como objetivo implementar uma infraestrutura automatizada utilizando **AWS CloudFormation**.  
O repositório contém documentação, template YAML e insights adquiridos durante a prática.

---

## 🎯 Objetivos de Aprendizagem
- Criar uma infraestrutura automatizada na AWS com **CloudFormation**.
- Documentar processos técnicos de forma clara e estruturada.
- Utilizar o GitHub como ferramenta de registro e compartilhamento.

---

## 🛠️ Tecnologias e Serviços Utilizados
- **AWS CloudFormation** → Criação automatizada de recursos.
- **Amazon S3** → Armazenamento de objetos.
- **AWS Lambda** → Funções serverless.
- **IAM** → Gerenciamento de permissões.
- **CloudWatch** → Monitoramento e logs.
cloudformation-infra-automatizada/
┣ 📂 images # prints do console AWS e outputs
┣ 📜 README.md # documentação
┗ 📜 infra_automatizada.yaml # template CloudFormation
---

## 📂 Estrutura do Repositório

---

## 📖 Passo a Passo da Implementação

### 1️⃣ Criar o Template CloudFormation
Exemplo YAML de template para criar um bucket S3 e uma função Lambda:

```yaml
AWSTemplateFormatVersion: '2010-09-09'
Description: Infraestrutura automatizada de exemplo
Resources:
  MeuBucketS3:
    Type: AWS::S3::Bucket
    Properties:
      BucketName: meu-bucket-automatizado-pamela

  MinhaLambdaFunction:
    Type: AWS::Lambda::Function
    Properties:
      FunctionName: LambdaExemplo
      Handler: index.lambda_handler
      Runtime: python3.9
      Role: arn:aws:iam::123456789012:role/minha-lambda-role
      Code:
        ZipFile: |
          def lambda_handler(event, context):
              print("Lambda executada com sucesso!")
              return {"status": "ok"}

Outputs:
  BucketNameOutput:
    Description: Nome do bucket criado
    Value: !Ref MeuBucketS3
2️⃣ Criar a Stack

Console AWS → CloudFormation → Create Stack → Upload Template.

Preencher parâmetros se houver.

Criar stack e aguardar provisionamento dos recursos.

3️⃣ Testar e Validar

Confirmar se os recursos (S3, Lambda) foram criados corretamente.

Testar funcionalidades básicas.

Verificar logs no CloudWatch.

📸 Evidências da Prática

Adicione prints da criação da stack, outputs e testes no console AWS:


💡 Insights e Aprendizados

Infraestrutura como código simplifica deploys e replicações.

CloudFormation permite versionamento de templates e rastreabilidade.

Outputs e parâmetros tornam a stack reutilizável e flexível.

🔗 Recursos Úteis

AWS CloudFormation Documentation

GitHub Markdown Guide

✨ Autor

Desenvolvido por Pamela Sama Dias Assis durante o bootcamp da DIO
.
