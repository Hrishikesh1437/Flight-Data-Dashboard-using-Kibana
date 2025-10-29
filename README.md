# 📊 ELK Stack Dashboard (Kibana + Elasticsearch)

This project sets up a **Kibana Dashboard** powered by **Elasticsearch** using **Docker Compose**.  
It allows you to visualize and explore data (like the **Sample Flight Data**) in an interactive Kibana dashboard.

---

## 🚀 Features

- Fully containerized ELK (Elasticsearch + Kibana) setup  
- Preconfigured **Kibana dashboard** accessible at:  
  [`http://localhost:5601/app/dashboards#/view/da0e0ec0-b4b5-11f0-8765-d1f3f51c9cb6`](http://localhost:5601/app/dashboards#/view/da0e0ec0-b4b5-11f0-8765-d1f3f51c9cb6)  
- Uses **Docker Compose** for easy startup and shutdown  
- Supports **Kibana Sample Data (Flights)** for quick visualization

---

## 🧱 Tech Stack

- **Elasticsearch 8.10.4**
- **Kibana 8.10.4**
- **Docker & Docker Compose**

---

## ⚙️ Project Structure

elk-dashboard/
│
├── docker-compose.yml # Docker setup for Elasticsearch & Kibana
├── README.md # Project documentation
└── (optional) data/ # Persistent Elasticsearch data (if volume mapped)

yaml
Copy code

---

## 🐳 Setup Instructions

### 1️⃣ Prerequisites
Make sure the following are installed:
- [Docker](https://www.docker.com/get-started)
- [Docker Compose](https://docs.docker.com/compose/install/)

---

### 2️⃣ Clone the Repository

git clone <your-repo-url>
cd elk-dashboard
3️⃣ Start the Services
Run the following command in the project directory:

bash
Copy code
docker compose up -d
This will start:

Elasticsearch on http://localhost:9200

Kibana on http://localhost:5601

4️⃣ Access Kibana
Once containers are running, open:

arduino
Copy code
http://localhost:5601
Go to "Add Data" → "Sample Data" → "Sample Flight Data"

Open your saved dashboard at:
http://localhost:5601/app/dashboards#/view/da0e0ec0-b4b5-11f0-8765-d1f3f51c9cb6

5️⃣ Stop the Services
To stop all containers:

bash
Copy code
docker compose down
To stop and remove all data volumes as well:

bash
Copy code
docker compose down -v
🧰 Troubleshooting
Error: connection refused
👉 Ensure both containers are running:

bash
Copy code
docker ps
and that http://localhost:9200 (Elasticsearch) is reachable.

Error: index not found
👉 Re-add Kibana Sample Data from Home → Sample Data → Flights.

📄 License
This project is open-source and available under the MIT License.

👨‍💻 Author
Hrishikesh
Built for hands-on data visualization and analytics practice using Kibana & Elasticsearch.
