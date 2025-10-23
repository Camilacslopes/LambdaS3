# Laboratório: Automatização com Lambda Function e S3

## Objetivo

Consolidar o entendimento sobre como automatizar tarefas na AWS usando **Lambda Functions** e **Amazon S3**. O foco é compreender o fluxo de eventos, permissões, logs e boas práticas para criar soluções sem servidor (serverless).

---

## Passo a passo

### 🧩 1. Criar um bucket S3

* Acesse o console da AWS → S3 → *Create bucket*.
* Defina um nome único, como `meu-lab-lambda-s3`.
* Mantenha o resto das configurações padrão e crie o bucket.

📌 *Dica:* organize objetos em pastas lógicas, como `input/` e `output/`, para simplificar o processamento.

---

### ⚙️ 2. Criar a Lambda Function

* Vá até o console da AWS → Lambda → *Create function*.
* Escolha **Author from scratch**.
* Nome: `processarArquivosS3`
* Runtime: **Python 3.11** (ou Node.js, se preferir)
* Role: crie uma nova role com permissão básica de leitura e escrita no S3 (`AmazonS3FullAccess` apenas para testes).

---

### 📤 3. Adicionar o código da Lambda

No editor online da AWS Lambda, cole o seguinte exemplo simples:

```python
import json
import boto3

s3 = boto3.client('s3')

def lambda_handler(event, context):
    for record in event['Records']:
        bucket = record['s3']['bucket']['name']
        key = record['s3']['object']['key']

        obj = s3.get_object(Bucket=bucket, Key=key)
        content = obj['Body'].read().decode('utf-8')

        print(f"Arquivo recebido: {key}")
        print(f"Conteúdo: {content}")

    return {'statusCode': 200, 'body': json.dumps('Processamento concluído!')}
```

---

### 🔔 4. Configurar o gatilho (trigger) do S3

* No painel da Lambda → *Configuration* → *Triggers* → *Add trigger*.
* Escolha **S3**.
* Selecione o bucket criado no passo 1.
* Evento: `PUT` (para acionar sempre que um novo arquivo for enviado).
* Salve as configurações.

Agora, sempre que um arquivo for adicionado ao bucket, a função Lambda será executada automaticamente.

---

### 🧪 5. Testar a automação

* No console do S3, envie um arquivo para o bucket (ex: `input/teste.json`).
* Vá até o console da Lambda → *Monitor* → *Logs (CloudWatch)* → veja o log da execução.

📊 Você deve ver mensagens como:

```
Arquivo recebido: input/teste.json
Conteúdo: { ... seu conteúdo ... }
```

---

### 🧰 6. Melhorias possíveis

* Gravar a saída processada em outra pasta (`output/`).
* Adicionar tratamento de erros e logs estruturados.
* Incluir filtros no gatilho (por extensão de arquivo, por exemplo `suffix: .json`).
* Integrar com SNS ou SQS para notificar outros sistemas.

---

## 📝 Anotações e insights

**1. Lambda + S3 é ideal para tarefas pontuais**
Usado em pipelines de dados, compressão de arquivos, conversão de formatos ou geração de relatórios automatizados.

**2. Limites e boas práticas**

* Tempo máximo de execução: 15 minutos.
* Evite usar bibliotecas muito grandes (aumentam o tempo de deploy e inicialização).
* Armazene variáveis sensíveis no *AWS Systems Manager Parameter Store* ou *Secrets Manager*.

**3. Logs e monitoramento**

* Use `print()` no código para gerar logs visíveis no CloudWatch.
* Crie métricas customizadas para contar quantos arquivos foram processados com sucesso ou falha.

**4. Segurança**

* Nunca conceda permissões amplas em produção. Prefira políticas específicas de leitura e escrita.

**5. Organização do bucket**

* Use prefixos (pastas) como `input/`, `processing/`, `output/` para facilitar o fluxo e evitar sobrescritas acidentais.

---

## ✅ Conclusão

Esse laboratório demonstra como eventos no S3 podem acionar funções Lambda automaticamente, criando um fluxo totalmente gerenciado e escalável.

A partir desse exemplo, é possível evoluir para pipelines mais complexos — como transformação de dados, notificações via SNS ou integração com DynamoDB e API Gateway.
