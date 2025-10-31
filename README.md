## ⚙️ Команди для збирання Lambda та деплою Terraform

```bash
cd lambda
zip validate.zip validate.py
zip log_metrics.zip log_metrics.py
terraform init
terraform apply
```

---

# 📟 MLOps Pipeline with AWS Step Functions

## 🔧 Manual Execution of Step Function

Щоб вручну запустити Step Function через AWS Console:

1. Зайди в AWS Management Console.
2. Відкрий сервіс **Step Functions**.
3. Перейди до вкладки **State machines**.
4. Знайди свою машину станів — наприклад: `MLOpsPipeline`.
5. Натисни кнопку **Start execution**.
6. Введи у поле **Name** щось на кшталт:
   ```
   train-<timestamp>
   ```
7. У полі **Input** введи JSON у такому форматі:

   ```json
   {
     "source": "manual",
     "commit": "test-commit"
   }
   ```

8. Натисни **Start execution** і слідкуй за виконанням у реальному часі.

---

## 🤖 GitLab CI Job

GitLab CI автоматично запускає AWS Step Function при кожному пуші до репозиторію.

Ось як виглядає job:

```yaml
stages:
  - train

train-model:
  stage: train
  image: python:3.11
  before_script:
    - pip install awscli
  script:
    - echo "🚀 Starting ML pipeline via Step Function"
    - |
      aws stepfunctions start-execution \
        --region us-east-1 \
        --state-machine-arn arn:aws:states:us-east-1:019959576624:stateMachine:MLOpsPipeline \
        --name "train-$(date +%s)" \
        --input "{\"source\":\"gitlab-ci\",\"commit\":\"$CI_COMMIT_SHORT_SHA\"}"
```

### Що відбувається:

- Встановлюється `awscli`.
- Запускається Step Function з унікальною назвою (наприклад `train-1761942131`).
- У вхідні дані передається:
  - `source`: `"gitlab-ci"`
  - `commit`: SHA останнього коміту

---

## 🧨 Successful Execution Example

```json
{
    "executionArn": "arn:aws:states:us-east-1:019959576624:execution:MLOpsPipeline:train-1761943470",
    "stateMachineArn": "arn:aws:states:us-east-1:019959576624:stateMachine:MLOpsPipeline",
    "name": "train-1761943470",
    "status": "SUCCEEDED",
    "startDate": "2025-10-31T22:44:31.238000+02:00",
    "stopDate": "2025-10-31T22:44:32.116000+02:00",
    "input": "{\"source\":\"gitlab-ci\",\"commit\":\"745e60cf\"}",
    "inputDetails": {
        "included": true
    },
    "output": "{\"status\": \"logged\"}",
    "outputDetails": {
        "included": true
    }
}
```