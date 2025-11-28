# netology-k8s-2-dz

### Что такое k8s?
Kubernetes - это система оркестрации контейнеров с открытым исходным кодом для автоматизации развертывания, масштабирования и управления контейнеризированными приложениями. K8s предоставляет платформу для управления контейнерами в кластерной среде.

### В чём преимущество контейнеризации над виртуализацией?
Легковесность: контейнеры используют общее ядро ОС, а виртуальные машины требуют полноценной ОС для каждой VM

Быстрота запуска: контейнеры запускаются за секунды, VM - за минуты

Эффективность ресурсов: контейнеры потребляют меньше памяти и CPU

Переносимость: контейнеры гарантируют одинаковое поведение в разных средах

Простота управления: упрощенный процесс развертывания и обновления

### В чём состоит принцип самоконтроля k8s?
Принцип самоконтроля (self-healing) Kubernetes заключается в автоматическом:

Перезапуске контейнеров при их сбое

Репликации контейнеров при отказе ноды

Замене контейнеров, не проходящих health-check

Пересоздании pods при их уничтожении

### Как вы думаете, зачем Вам понимать принципы деплоя в k8s?
Понимание принципов деплоя в k8s необходимо для:

Эффективного управления ML-моделями в production

Обеспечения отказоустойчивости ML-сервисов

Автоматизации масштабирования под нагрузкой

Реализации CI/CD пайплайнов для ML

Управления ресурсами и мониторинга ML-приложений

### Какое из средств управления секретами наиболее распространено в использовании совместно с k8s?

HashiCorp Vault 

Kubernetes Secrets 

AWS Secrets Manager / Azure Key Vault 

Sealed Secrets

### Какие типы нод есть в k8s, каковы их базовые функции?
Master Node (Control Plane):

Управление кластером

Принятие решений о планировании

Обнаружение сервисов

Отслеживание состояния кластера

Worker Node:

Запуск рабочих нагрузок (pods)

Предоставление ресурсов (CPU, memory, storage)

Отчетность о состоянии в control plane

## Kubernetes манифест

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: netology-ml
  labels:
    app: netology-ml
spec:
  replicas: 2
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxSurge: 1
      maxUnavailable: 0
  selector:
    matchLabels:
      app: netology-ml
  template:
    metadata:
      labels:
        app: netology-ml
    spec:
      containers:
      - name: tomcat
        image: tomcat:8.5.69
        ports:
        - containerPort: 8080
        resources:
          requests:
            memory: "256Mi"
            cpu: "250m"
          limits:
            memory: "512Mi"
            cpu: "500m"
        livenessProbe:
          httpGet:
            path: /
            port: 8080
          initialDelaySeconds: 30
          periodSeconds: 10
        readinessProbe:
          httpGet:
            path: /
            port: 8080
          initialDelaySeconds: 5
          periodSeconds: 5
---
apiVersion: v1
kind: Service
metadata:
  name: netology-ml-service
spec:
  selector:
    app: netology-ml
  ports:
    - protocol: TCP
      port: 80
      targetPort: 8080
  type: ClusterIP
