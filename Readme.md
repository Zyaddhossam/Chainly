<div align="center">

<img src="./Logo/Logo.png" alt="Chainly logo" width="180">

# Chainly

**Smart Supply Chain Management Platform**

AI defect detection · Demand forecasting · Digital Twin · Chatbot

![Azure](https://img.shields.io/badge/Microsoft_Azure-0078D4)
![Huawei Cloud](https://img.shields.io/badge/Huawei_Cloud-C7000B?logo=huawei&logoColor=white)

[Overview](#overview) · [Features](#key-features) · [Demos](#application-showcase) · [Architecture](#system-architecture) · [Deployment](#deployment-process) · [Cloud](#cloud-architecture) · [CI/CD](#cicd-pipeline) · [Achievements](#achievements) . [Conclusion](#conclusion)

</div>

---

## Overview

Chainly is an integrated, customizable Industry 4.0 platform designed to optimize manufacturing and supply chain operations through intelligent automation, predictive analytics, and data-driven decision-making. It provides a unified solution for manufacturing companies, factories, logistics operators, and supply chain stakeholders seeking to improve operational efficiency, visibility, and resilience.

Chainly addresses several critical inefficiencies in the manufacturing and logistics sectors, including inaccurate manual demand planning, limited real-time visibility into supply chain risks, high product defect rates caused by human error, and fragmented data between suppliers and producers.

By employing advanced Industry 4.0 technologies, the platform digitizes operational decision-making, enables dynamic simulation of logistics scenarios through Digital Twins, and provides automated quality control using Computer Vision.

These integrated capabilities aim to minimize forecasting errors and production waste, improve operational resilience, and optimize resource allocation through intelligent supplier selection.

What distinguishes Chainly is its ready-to-deploy and customizable architecture, allowing businesses to adopt the platform as an integrated solution while tailoring its modules, workflows, and capabilities to their specific operational requirements, rather than building a solution from scratch.

Ultimately, Chainly transforms traditional reactive operations into a proactive, intelligent ecosystem where data drives planning, monitoring, and decision-making across the supply chain.

### Key Objectives
- **Optimize Supply Chain Operations**: Streamline processes from procurement to delivery
- **AI-Powered Insights**: Leverage machine learning for demand forecasting and trend analysis
- **Quality Assurance**: Automated defect detection through computer vision
- **Sustainability Focus**: Track and optimize environmental impact
- **Real-time Monitoring**: Live tracking of orders, supplies, and operations

---
## Key Features

Chainly integrates AI-powered technologies and intelligent supply chain management tools into a unified platform, providing the following key features:

### Core Features

- **AI-Powered Defect Detection:** Automate product quality inspection using Computer Vision to identify, classify, and report manufacturing defects.
- **AI Demand Forecasting:** Predict future product demand using machine learning models to support production planning and inventory optimization.
- **Digital Twin Simulation:** Create virtual representations of supply chain operations to simulate scenarios, identify potential risks, and evaluate operational performance.
- **Intelligent Supplier Selection:** Evaluate and rank suppliers based on cost, reliability, performance, and sustainability metrics.
- **AI-Powered Chatbot:** Provide intelligent customer assistance for order tracking, product availability, shipping inquiries, and support requests.
- **Real-Time Order Tracking:** Monitor shipment status, delivery progress, and order locations through interactive tracking.
- **Sustainability & Carbon Optimization:** Track supplier carbon footprints and support environmentally responsible sourcing decisions.
- **Smart Order & Inventory Management:** Manage orders, raw materials, supplies, and production-related operations through centralized workflows.

### Platform Capabilities

- **Interactive Analytics Dashboard:** Visualize key operational metrics, demand trends, production performance, order statistics, and quality insights.
- **Backend & RESTful API Services:** Provide centralized business logic, data management, AI service integration, and secure communication between platform components.
- **Authentication & Role-Based Access Control:** Secure platform access and manage permissions based on user roles.
- **Mobile Application:** Extend Chainly's core capabilities to mobile users, supporting operational management, order tracking, AI-powered features, and notifications.
- **Smart QR & Barcode Scanning:** Scan and identify orders to facilitate order management and tracking workflows.

## Application Showcase

Explore Chainly's key features and overall web application through the following demos:

> Click a preview to open the full video.

<table>
<tr>
<td width="50%" valign="top">
<a href="./Demos/Defect_Detection.mp4"><img src="./Demos/previews/Defect_Detection.gif" alt="Defect Detection demo" width="100%"></a>
<h3 align="center">Defect Detection</h3>
<p align="center">Identifies and analyzes manufacturing defects with computer vision.</p>
</td>
<td width="50%" valign="top">
<a href="./Demos/Demand_Forecasting.mp4"><img src="./Demos/previews/Demand_Forecasting.gif" alt="Demand Forcasting demo" width="100%"></a>
<h3 align="center">Demand Forecasting</h3>
<p align="center">Predicts future demand to support planning and decisions.</p>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="./Demos/Digital_Twin.mp4"><img src="./Demos/previews/Digital_Twin.gif" alt="Digital Twin demo" width="100%"></a>
<h3 align="center">Digital Twin</h3>
<p align="center">A virtual replica of operations for real-time monitoring.</p>
</td>
<td width="50%" valign="top">
<a href="./Demos/Web_Demo.mp4"><img src="./Demos/previews/Web_Demo.gif" alt="Web Demo demo" width="100%"></a>
<h3 align="center">Web Application</h3>
<p align="center">Walkthrough of the interface, dashboards and features.</p>
</td>
</tr>
</table>

## System Architecture

Chainly follows a layered, cloud-based architecture that connects users to AI-powered services and a digital twin.

<p align="center">
  <img src="./Diagrams/Arch%20Diagram.png" alt="Chainly system architecture" width="900">
</p>

| Layer | Role |
|---|---|
| **Users** | Managers and employees receive insights, while customers can make order inquiries. |
| **Application Layer** | Web and mobile apps provide the interface and send requests to the backend. |
| **Backend Layer** | A RESTful API routes each request to the appropriate ML service. |
| **ML Layer** | A computer vision model processes video, a forecasting model predicts demand, and an NLP chatbot handles order status queries. |
| **Data Layer** | A database stores reports and predictions and serves order status information. |
| **Digital Twin Layer** | Uses real-time data for simulation, predictive modeling and visibility, then returns the results to the application. |

## Deployment Process

### 1. Deployment Strategy

Due to the large scale and complexity of the Chainly system, the deployment process was handled on a feature-by-feature basis. Each feature was deployed individually to ensure better control over its infrastructure and resources.

This approach allowed each component of the system to be designed with scalability, security, and reliability in mind. By managing features independently, it became easier to optimize resource allocation, apply security best practices, and ensure that each part of the system could scale according to its specific workload requirements.

This modular deployment strategy also improves maintainability and simplifies future updates or scaling of individual system components without affecting the entire platform.

### 2. AI Feature Containerization

Certain AI-related components in the Chainly system were containerized to ensure flexible deployment and scalability. These containers encapsulate the required AI models, dependencies, and runtime environment, allowing the services to run consistently across the cloud infrastructure.

### 3. Container Image Management

The container images used for the AI services were stored and managed in **Azure Container Registry (ACR)**. This provides a secure and centralized repository for container images, making it easier to manage versions and deploy updates when needed.

### 4. AI Service Deployment

The AI containers were deployed using Azure container services, allowing the AI workloads to run independently from the main application components. This architecture ensures that AI processing tasks can scale according to demand without affecting the performance of the core system.

### 5. Application Hosting

The main web application of Chainly is hosted on **Azure App Service**, which provides a fully managed environment for deploying and scaling the application.

## Cloud Architecture

### Microsoft Azure

The following cloud architecture diagrams illustrate how different components of the Chainly system are deployed within the Microsoft Azure cloud environment. These diagrams demonstrate how Azure services interact to support different system features while ensuring scalability, security, and high availability.

Since the system includes multiple complex features, separate cloud architecture diagrams are provided to illustrate how each feature is deployed and integrated with the overall platform infrastructure.

<p align="center">
  <img src="./Diagrams/Azure/CV.gif" alt="Computer Vision Feature Architecture" width="900">
</p>

<p align="center"><em>Computer Vision Feature Architecture</em></p>


<p align="center">
  <img src="./Diagrams/Azure/Demand%20Forecasting.gif" alt="AI Demand Forecasting Feature Architecture" width="900">
</p>

<p align="center"><em>AI Demand Forecasting Feature Architecture</em></p>

<p align="center">
  <img src="./Diagrams/Azure/Web%20App.gif" alt="Backend Architecture" width="900">
</p>

<p align="center"><em>Backend Architecture</em></p>

<p align="center">
  <img src="./Diagrams/Azure/ChatBot.gif" alt="ChatBot Architecture" width="900">
</p>

<p align="center"><em>ChatBot Architecture</em></p>


### Huawei Cloud

The following cloud architecture diagram illustrates how different components of the Chainly system are deployed within the Huawei Cloud environment. This diagram demonstrates how Huawei Cloud services interact to support the platform's core features while ensuring scalability, security, and high availability.

<p align="center">
  <img src="./Diagrams/Huawei/Diagram.png" alt="Huawei Cloud Architecture" width="900">
</p>

<p align="center"><em>Huawei Cloud Architecture</em></p>

## Services Used

### 1. Microsoft Azure Services Used

| Service Name | Use |
|---|---|
| <img src="./Icons/app-services.png" width="48" alt="Azure App Service icon"><br>Azure App Service | Used to host and run the Chainly web application. It provides a fully managed platform for deploying and scaling web applications in the cloud. |
| <img src="./Icons/virtual-machines-classic.png" width="48" alt="Azure Virtual Machines icon"><br>Azure Virtual Machines | Used to provide flexible computing resources for running specific services or workloads that require dedicated infrastructure. |
| <img src="./Icons/sql-database.png" width="48" alt="Azure SQL Database icon"><br>Azure SQL Database | Used to store and manage the application’s relational data with high availability, security, and performance. |
| <img src="./Icons/key-vaults.png" width="48" alt="Azure Key Vault icon"><br>Azure Key Vault | Used to securely store sensitive information such as API keys, secrets, and connection strings required by the application. |
| <img src="./Icons/container-registries.png" width="48" alt="Azure Container Registry icon"><br>Azure Container Registry | Used to store and manage container images that are used to deploy application services in a secure and scalable way. |
| <img src="./Icons/worker-container-app.png" width="48" alt="Azure Container App icon"><br>Azure Container App | Used to run containerized components of the system, enabling efficient deployment and scalability of application services. |
| <img src="./Icons/ai-studio.png" width="48" alt="Azure AI Foundry icon"><br>Azure AI Foundry | Used to integrate AI capabilities within the Chainly system, enabling intelligent features powered by Microsoft’s AI services. |

### 2. Huawei Services Used

<p align="center">
  <img src="./Icons/Huawei.png" alt="Huawei Services Used" width="900">
</p>

<p align="center"><em>Huawei Services Used</em></p>

## CI/CD Pipeline

The Chainly deployment process incorporates a **CI/CD pipeline** using GitHub Actions to automate the build and deployment of system components. Dedicated workflows are configured to handle the build, packaging, and deployment processes for different parts of the platform, ensuring that updates can be delivered efficiently and consistently.

When developers push new changes to the source repository, the corresponding workflow is triggered automatically. Each workflow executes the required build steps, prepares the updated components, and handles their deployment within the Azure environment.

For AI-related services, container images are built during the pipeline process and pushed to **Azure Container Registry (ACR)**. These images are then deployed to the container infrastructure responsible for running AI workloads.

The web application is deployed to **Azure App Service**, while application data is stored in **Azure SQL Database**. Sensitive configuration values required during deployment are securely managed through **Azure Key Vault**.

The following example provides a **code snippet from one of the GitHub Actions YAML workflow files**, demonstrating part of the automated build and deployment process for the Angular web application.

<details>
<summary><b>View the web app deployment workflow</b></summary>

```yaml
name: Build and Deploy Angular App to Azure Web App - cahinly

on:
  push:
    branches:
      - master
  workflow_dispatch:

jobs:
  build-and-deploy:
    runs-on: ubuntu-latest

    permissions:
      id-token: write
      contents: read

    steps:
      - name: Checkout repository
        uses: actions/checkout@v4

      - name: Setup Node.js
        uses: actions/setup-node@v3
        with:
          node-version: '22.x'
          cache: 'npm'

      - name: Install dependencies
        run: npm install

      - name: Build Angular production
        run: npm run build -- --configuration production

      - name: Login to Azure
        uses: azure/login@v2
        with:
          client-id: ${{ secrets.AZUREAPPSERVICE_CLIENTID_EDB66B41F36342F9BA3765E0B4DA9772 }}
          tenant-id: ${{ secrets.AZUREAPPSERVICE_TENANTID_46395FC9C0C141A3A3473710049FDA45 }}
          subscription-id: ${{ secrets.AZUREAPPSERVICE_SUBSCRIPTIONID_097F4B1D4CCA4AA89F9BFAFB910A065A }}

      - name: Deploy to Azure Web App
        uses: azure/webapps-deploy@v3
        with:
          app-name: 'cahinly'
          slot-name: 'Production'
          package: ./dist/Chainly_Web/browser
```

</details>


## Achievements

Throughout 2025–2026, Team Chainly participated in and earned recognition across several competitions, innovation challenges, and entrepreneurship programs.

These achievements include multiple awards, grants, and financial support opportunities, with a combined value exceeding EGP 150,000, awarded to Team Chainly in recognition of its innovation, technical development, and potential impact.

The following highlights showcase some of the competitions, awards, and financial support opportunities earned by the team throughout this journey.

<p align="center">
  <img src="./Demos/Achievements.jpg" alt="Huawei Services Used" width="900">
</p>

<p align="center"><em>Achievements</em></p>

## Conclusion

Chainly brings defect detection, demand forecasting, Digital Twin simulation and intelligent assistance together in one cloud-based platform. By connecting these capabilities, it helps manufacturers move from reacting to problems toward anticipating them, with better visibility and data-driven decisions across the supply chain. Its modular architecture also leaves room to add features and tailor the platform to different business needs.

## License

This project is private and proprietary. All rights reserved.

---

<div align="center">
  <p><strong>Chainly</strong> — Smart Supply Chain Management</p>
  <p>© 2026 SCM-DevIgnite. All rights reserved.</p>
</div>

<p align="center">
  <img src="./Logo/Logo.png" alt="Chainly Logo" width="180"/>
</p>
