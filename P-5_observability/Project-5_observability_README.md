**📌 KinD (AWS EC2) — Observability with Prometheus & Grafana**

A DevOps project demonstrating observability on Kubernetes using Prometheus and Grafana, deployed inside a KinD cluster running on AWS EC2.
This project focuses on monitoring application and cluster performance with live dashboards.

📌 This project is for learning purposes and is inspired by TrainWithShubham’s tutorial.

🎥 Reference: https://www.youtube.com/watch?v=DXZUunEeHqM

This is not an original project.

**🎯 Project Purpose:**

🔸Set up a Kubernetes cluster using KinD on an EC2 instance.

🔸Deploy a multi-service Voting App.

🔸Install Prometheus for metrics collection.

🔸Install Grafana for visualization of metrics.

🔸Enable monitoring for workloads and cluster health.

🔸Understand observability concepts used in real DevOps workflows.

**🧩 Application Architecture:**

<img width="865" height="437" alt="image" src="https://github.com/user-attachments/assets/9514d7dd-e03c-4c77-b60d-f0443033f4dd" />

**🧱 Prerequisites**

To run this project, you need:

🔸AWS EC2 instance

🔸Docker installed

🔸Kind (Kubernetes in Docker)

🔸Working Kubernetes cluster

🔸Prometheus and Grafana deployment manifests

🔸GitHub repository

🔸Full Voting App microservices:

    - Python frontend

    -  Redis backend

    - .NET worker service

    - PostgreSQL database with persistent storage

    - Node.js results service


**▶️ How to Run This Project:**

1️⃣ Launch an EC2 instance on AWS and install Docker & Kind.

2️⃣ Create a KinD cluster inside the instance.

3️⃣ Deploy all Voting App microservices into Kubernetes.

4️⃣ Install Prometheus to scrape metrics from cluster/services.

5️⃣ Deploy Grafana and import monitoring dashboards.

6️⃣ Test the application by voting and watching real-time metrics.


**🔍 What Can  Be Observed:**

🔸 CPU & memory usage of pods.

🔸 Node resource utilization.

🔸 Application request metrics.

🔸 Redis/DB activity.

🔸 Service uptime and health monitoring.

🔸 Monitoring happens live inside Grafana dashboards.


**📸 Screenshots:**

🔸EC2 instance details: ⬇︎


<img width="940" height="529" alt="image" src="https://github.com/user-attachments/assets/277bfecb-68df-492a-856a-c88edf546eca" />


<img width="940" height="529" alt="image" src="https://github.com/user-attachments/assets/f809c62b-5f58-4ae3-9fe2-ec5e51ac3a11" />


🔸kubectl get pods: ⬇︎

<img width="940" height="397" alt="image" src="https://github.com/user-attachments/assets/0b281b86-54fb-4839-b28c-1a876d38a7b0" />


🔸Installing Helm, grafana, prometheus: ⬇︎


<img width="940" height="401" alt="image" src="https://github.com/user-attachments/assets/51744137-c455-4add-aebe-f8176941e259" />



<img width="940" height="529" alt="image" src="https://github.com/user-attachments/assets/8283d065-785b-4fde-99f4-06e7e38d6fe2" />



<img width="940" height="456" alt="image" src="https://github.com/user-attachments/assets/6587be95-4bab-47a1-a410-fd366390ed9a" />



🔸Voting App webpage ⬇︎


<img width="940" height="529" alt="image" src="https://github.com/user-attachments/assets/23bfe480-7206-4d08-9268-478780107590" />


🔸Prometheus targets ⬇︎


<img width="940" height="529" alt="image" src="https://github.com/user-attachments/assets/028ae66d-02bb-4f57-a631-7a7534fb262a" />


<img width="940" height="529" alt="image" src="https://github.com/user-attachments/assets/2f6e5bfe-9884-418e-9fa2-003a3a802aec" />


🔸Prometheus dashboard ⬇︎


<img width="940" height="529" alt="image" src="https://github.com/user-attachments/assets/7b131297-26bf-4d33-afee-a652fb4bf344" />


<img width="940" height="529" alt="image" src="https://github.com/user-attachments/assets/5234a794-32d3-4c57-b151-16129f6dafab" />


🔸Grafana dashboards ⬇︎

<img width="940" height="377" alt="image" src="https://github.com/user-attachments/assets/d195e9a7-a78d-4298-a15d-1c3007f3c7f8" />


<img width="940" height="531" alt="image" src="https://github.com/user-attachments/assets/158a1a2a-6c3d-4e5e-9f4c-79ac06769389" />


<img width="940" height="529" alt="image" src="https://github.com/user-attachments/assets/be12c100-dc86-42cf-8cee-868dc715455e" />




** Conclusion : **
This project helped me gain practical experience in:

•	Setting up Kubernetes clusters inside Docker

•	Deploying distributed microservices in the cloud

•	Monitoring Kubernetes workloads with Prometheus

•	Visualizing performance & health using Grafana

•	Implementing observability — a critical skill for DevOps roles

It strengthens my understanding of how production environments are monitored and analyzed for reliability.





