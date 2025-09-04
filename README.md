# AWS-Lambda-e-S3

1) Pré-requisitos

Conta AWS ativa com permissões para Lambda e S3.

AWS CLI configurada:

aws configure


Git instalado e conta no GitHub.

2) Estrutura do Repositório
lab-lambda-s3/
├─ templates/
│  └─ lambda-s3.yml     # Template CloudFormation
├─ src/
│  └─ lambda_function.py # Código da função Lambda
├─ images/               # Prints ou diagramas (opcional)
└─ README.md             # Documentação

3) Planejamento da Automação

Serviço de armazenamento: Amazon S3

Serviço de processamento: AWS Lambda

Caso de uso: disparar uma função Lambda automaticamente sempre que um arquivo for enviado ao bucket S3.

4) Template CloudFormation

Arquivo templates/lambda-s3.yml:

AWSTemplateFormatVersion: '2010-09-09'
Description: 'Automação com Lambda e S3'

Parameters:
  EnvironmentName:
    Type: String
    Default: dev

Resources:
  S3Bucket:
    Type: AWS::S3::Bucket
    Properties:
      BucketName: !Sub 'lab-lambda-s3-${EnvironmentName}'
      NotificationConfiguration:
        LambdaConfigurations:
          - Event: s3:ObjectCreated:*
            Function: !GetAtt LambdaFunction.Arn

  LambdaExecutionRole:
    Type: AWS::IAM::Role
    Properties:
      RoleName: !Sub 'lambda-s3-role-${EnvironmentName}'
      AssumeRolePolicyDocument:
        Version: '2012-10-17'
        Statement:
          - Effect: Allow
            Principal:
              Service: lambda.amazonaws.com
            Action: sts:AssumeRole
      ManagedPolicyArns:
        - arn:aws:iam::aws:policy/service-role/AWSLambdaBasicExecutionRole
        - arn:aws:iam::aws:policy/AmazonS3FullAccess

  LambdaFunction:
    Type: AWS::Lambda::Function
    Properties:
      FunctionName: !Sub 'lambda-s3-${EnvironmentName}'
      Handler: lambda_function.lambda_handler
      Runtime: python3.9
      Role: !GetAtt LambdaExecutionRole.Arn
      Code:
        S3Bucket: meu-bucket-codigo
        S3Key: lambda_function.zip

  LambdaPermission:
    Type: AWS::Lambda::Permission
    Properties:
      Action: lambda:InvokeFunction
      FunctionName: !Ref LambdaFunction
      Principal: s3.amazonaws.com
      SourceArn: !GetAtt S3Bucket.Arn

5) Código da Função Lambda

Arquivo src/lambda_function.py:

import json

def lambda_handler(event, context):
    print("Novo evento recebido do S3:")
    print(json.dumps(event))
    return {
        'statusCode': 200,
        'body': json.dumps('Execução concluída com sucesso!')
    }

6) Deploy Manual com AWS CLI

Compactar o código Lambda:

cd src
zip ../lambda_function.zip lambda_function.py
cd ..
aws s3 cp lambda_function.zip s3://meu-bucket-codigo/


Criar o stack com CloudFormation:

aws cloudformation create-stack \
  --stack-name lab-lambda-s3-dev \
  --template-body file://templates/lambda-s3.yml \
  --parameters ParameterKey=EnvironmentName,ParameterValue=dev \
  --capabilities CAPABILITY_IAM

7) Testes

Fazer upload de um arquivo no bucket S3 criado.

Verificar os logs no CloudWatch para confirmar a execução da Lambda.

8) Boas Práticas

Usar nomes de buckets e funções parametrizados para evitar conflitos.

Controlar permissões da IAM Role com princípio de menor privilégio.

Versionar o código da Lambda.

Utilizar ambientes separados (dev, stg, prod).
