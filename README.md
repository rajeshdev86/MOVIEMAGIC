<div align="center">

<img width="100%" src="https://capsule-render.vercel.app/api?type=waving&color=0:090B20,50:7928CA,100:FF0080&height=240&section=header&text=MOVIE%20MAGIC&fontSize=65&fontColor=FFFFFF&animation=fadeIn&fontAlignY=38&desc=Smart%20Movie%20Ticket%20Booking%20System&descAlignY=60&descSize=18"/>

<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=23&duration=3000&pause=1000&color=FF4081&center=true&vCenter=true&width=700&lines=Welcome+to+Movie+Magic;Cinema+Reimagined;Powered+by+AWS+Cloud;Search+.+Select+.+Book+.+Enjoy" alt="Typing animation"/>

<br/>

[![Live Demo](https://img.shields.io/badge/🎬_LIVE_DEMO-BOOK_NOW-FF0055?style=for-the-badge)](http://moviemagicbooking.duckdns.org)
[![AWS](https://img.shields.io/badge/Hosted_on-AWS-FF9900?style=for-the-badge&logo=amazonwebservices)](https://aws.amazon.com/)
[![GitHub](https://img.shields.io/badge/Source_Code-GitHub-181717?style=for-the-badge&logo=github)](https://github.com/rajeshdev86/MOVIEMAGIC)

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![Flask](https://img.shields.io/badge/Flask-000000?style=flat-square&logo=flask)
![AWS](https://img.shields.io/badge/AWS-232F3E?style=flat-square&logo=amazonwebservices)
![Status](https://img.shields.io/badge/Project-Capstone-blueviolet?style=flat-square)

</div>

---

## 🎬 About Movie Magic

**Movie Magic** is a cloud-based smart movie ticket booking system designed to deliver a modern, cinematic and user-friendly booking experience.

The application combines a premium glassmorphism interface with a Python Flask backend and AWS cloud infrastructure.

Developed as part of the **SkillWallet Lastmile AWS Cloud Practitioner Capstone Project**.

---

## 🌐 Live Deployment

<div align="center">

### Experience Cinema Reimagined

[![Launch Movie Magic](https://img.shields.io/badge/LAUNCH_MOVIE_MAGIC-FF006E?style=for-the-badge&logo=googlechrome&logoColor=white)](http://moviemagicbooking.duckdns.org)

**http://moviemagicbooking.duckdns.org**

</div>

---

## ✨ Key Features

| Feature | Description |
| :--- | :--- |
| 🔐 Authentication | User registration and secure password hashing |
| 🎥 Movie Discovery | Search and explore movie listings |
| 📍 Location Filters | Discover movies by city |
| 🎭 Genre Filters | Browse movies by genre |
| 🕒 Showtimes | Select preferred dates and showtimes |
| 💺 Seat Selection | Interactive seat booking |
| 🛡️ Transactional Booking | Designed to prevent duplicate seat reservations |
| 💳 Demo Checkout | Simulated payment workflow |
| 🎟️ Digital Tickets | QR-code-based booking tickets |
| 📧 Notifications | Amazon SNS booking notifications |
| 📊 Admin Dashboard | Booking reports and insights |
| ☁️ Cloud Monitoring | Amazon CloudWatch logs and metrics |
| 🎨 Premium UI | Cinematic glassmorphism design |

---

## 🛠️ Technology Stack

<div align="center">

<img src="https://skillicons.dev/icons?i=python,flask,html,css,js,aws,nginx,linux,git,github,vscode&perline=6"/>

</div>

### AWS Cloud Services

<div align="center">

![EC2](https://img.shields.io/badge/Amazon_EC2-FF9900?style=for-the-badge&logo=amazonec2&logoColor=white)
![DynamoDB](https://img.shields.io/badge/Amazon_DynamoDB-4053D6?style=for-the-badge&logo=amazondynamodb&logoColor=white)
![SNS](https://img.shields.io/badge/Amazon_SNS-E7157B?style=for-the-badge)
![IAM](https://img.shields.io/badge/AWS_IAM-DD344C?style=for-the-badge)
![CloudWatch](https://img.shields.io/badge/CloudWatch-FF4F8B?style=for-the-badge&logo=amazoncloudwatch&logoColor=white)
![Nginx](https://img.shields.io/badge/Nginx-009639?style=for-the-badge&logo=nginx&logoColor=white)
![Gunicorn](https://img.shields.io/badge/Gunicorn-499848?style=for-the-badge&logo=gunicorn&logoColor=white)

</div>

---

## 🏗️ AWS Cloud Architecture

```mermaid
flowchart TD
    U["👤 User Browser"] --> DNS["🌐 DuckDNS"]
    DNS --> EC2

    subgraph EC2["☁️ Amazon EC2"]
        N["Nginx Reverse Proxy"]
        G["Gunicorn WSGI Server"]
        F["Python Flask Application"]
        N --> G --> F
    end

    F --> DB["Amazon DynamoDB"]
    F --> SNS["Amazon SNS"]
    SNS --> MAIL["📧 Email Notification"]
    EC2 --> CW["Amazon CloudWatch"]
    IAM["AWS IAM Role"] -. Permissions .-> EC2

    style EC2 fill:#232f3e,color:#fff,stroke:#ff9900
    style DB fill:#4053d6,color:#fff
    style SNS fill:#e7157b,color:#fff
    style CW fill:#7928ca,color:#fff
    style IAM fill:#dd344c,color:#fff
    style F fill:#ff4081,color:#fff
    style DNS fill:#009688,color:#fff
```

---

## 🔄 Application Workflow

```mermaid
flowchart LR
    A[Register / Login] --> B[Browse Movies]
    B --> C[Select Showtime]
    C --> D[Choose Seats]
    D --> E[Demo Checkout]
    E --> F[Confirm Booking]
    F --> G[QR Ticket]
    F --> H[SNS Email]

    style A fill:#7928ca,color:#fff
    style F fill:#ff006e,color:#fff
    style G fill:#009688,color:#fff
    style H fill:#4053d6,color:#fff
```

---

## 📂 Project Structure

```text
MOVIEMAGIC/
│
├── app.py
├── requirements.txt
├── README.md
├── .gitignore
│
├── templates/
│   ├── base.html
│   ├── home.html
│   ├── auth.html
│   ├── movie.html
│   ├── checkout.html
│   ├── bookings.html
│   └── admin.html
│
├── static/
│   └── Frontend assets
│
└── aws/
    ├── iam-policy.json
    ├── nginx.conf
    ├── movie-magic.service
    └── cloudwatch-agent.json
```

---

## 🚀 Local Installation

### 1. Clone the repository

```bash
git clone https://github.com/rajeshdev86/MOVIEMAGIC.git
cd MOVIEMAGIC
```

### 2. Create a virtual environment

```bash
python -m venv .venv
```

Linux:

```bash
source .venv/bin/activate
```

Windows PowerShell:

```powershell
.venv\Scripts\Activate.ps1
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

### 4. Run the application

```bash
python app.py
```

Open:

```text
http://localhost:5000
```

Local mode uses SQLite for demonstration.

---

## ☁️ AWS Deployment

| AWS Service | Purpose |
| :--- | :--- |
| Amazon EC2 | Application hosting |
| Amazon DynamoDB | User and booking data storage |
| Amazon SNS | Email notifications |
| AWS IAM | Role-based cloud permissions |
| Amazon CloudWatch | Logs and resource monitoring |
| Nginx | Reverse proxy |
| Gunicorn | Flask application server |
| DuckDNS | Project-name domain |

### Environment Configuration

Configure the following environment variables securely on the server.

```env
STORAGE=aws
TABLE=MOVIEMAGIC
AWS_DEFAULT_REGION=ap-southeast-2
SNS_TOPIC_ARN=YOUR_SNS_TOPIC_ARN
SECRET_KEY=YOUR_SECURE_SECRET_KEY
ADMIN_EMAIL=YOUR_ADMIN_EMAIL
HTTPS=0
```

Never commit real credentials or secret keys.

---

## 🔒 Security Features

- Password hashing
- CSRF protection
- IAM role-based AWS access
- Transactional seat reservations
- Environment-based configuration
- Session-based authentication
- Nginx reverse proxy

HTTPS is recommended before real-world use.

---

## 📸 Project Screenshots

Add screenshots of the following pages:

- Homepage
- Movie selection
- Seat booking
- Booking confirmation
- QR ticket
- DynamoDB records
- SNS email
- CloudWatch monitoring

---

## 🎓 Learning Outcomes

This project demonstrates practical knowledge of:

- AWS cloud architecture
- Full-stack application development
- NoSQL database integration
- Cloud-based notifications
- Identity and access management
- Linux server administration
- Application deployment
- Monitoring and troubleshooting

---

## 📌 Project Scope

Movie Magic is an educational capstone project.

Movie listings are sample data, payments are simulated, and SNS notifications are delivered to configured topic subscribers.

---

## 👨‍💻 Developer

<div align="center">

### K. Rajesh

**AWS Cloud Practitioner Capstone Project**

[![GitHub](https://img.shields.io/badge/GitHub-rajeshdev86-181717?style=for-the-badge&logo=github)](https://github.com/rajeshdev86)

### ⭐ Star this repository if you like the project!

<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&size=20&duration=3000&pause=1000&color=FF4081&center=true&vCenter=true&width=600&lines=Thank+You+For+Visiting;Built+With+Passion;Powered+By+AWS+Cloud"/>

<img width="100%" src="https://capsule-render.vercel.app/api?type=waving&color=0:FF0080,50:7928CA,100:090B20&height=130&section=footer"/>

</div>
