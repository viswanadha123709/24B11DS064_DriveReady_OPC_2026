
# Karthik Agencies – AC Sales & Service Bot 🤖

An AI-powered command-line assistant for **Karthik Agencies (Air Conditioner Sales & Service), T. Nagar, Rajahmundry**, built using **Python, LangChain, LangGraph and Groq LLM**.

The chatbot allows customers to interact in natural language. It automatically identifies customer intent, answers product and service enquiries, extracts service booking details, and requests owner approval before confirming a service request.

## 🚀 Features

- **Intent Classification:** Identifies whether a customer wants to book a service or make an enquiry.
- **Service Booking:** Supports AC installation, repair, gas refilling, AMC and uninstallation.
- **Structured Data Extraction:** Extracts customer name, phone number, service type, address, preferred date and additional details using Pydantic.
- **Product Enquiries:** Answers questions about AC models, specifications, prices, warranties and availability.
- **Service Price Information:** Retrieves starting prices from the service catalogue.
- **Human-in-the-Loop Approval:** Allows the owner to approve, decline, reschedule or send a custom reply.
- **Request Management:** Stores service requests and their status in a CSV file.
- **Stateful Workflow:** Uses LangGraph for state management, conditional routing and interruptions.

## 🛠️ Tech Stack

| Technology | Purpose |
|---|---|
| Python | Core programming language |
| LangChain | LLM integration and structured output |
| LangGraph | Workflow orchestration and state management |
| Groq | LLM inference |
| GPT-OSS-20B | Language model |
| Pydantic | Structured data validation |
| CSV | Service request storage |
| python-dotenv | Environment variable management |

## 🏗️ Architecture

The application follows a workflow-based architecture using LangGraph.

```text
             Customer Message
                    |
                    v
             Intent Classifier
                    |
           +--------+--------+
           |                 |
           v                 v
      Service Request      Enquiry
           |                 |
           v                 v
      Data Extraction    Read Catalogue
           |                 |
           v                 v
      Get Service Price   Generate Answer
           |
           v
      Owner Approval
           |
     +-----+------+-----------+
     |            |           |
     v            v           v
   Approve      Decline    Reschedule
     |            |           |
     +------------+-----------+
                  |
                  v
             Save to CSV
                  |
                  v
            Final Response
```

## ⚙️ How It Works

**1. Intent Classification**

The LLM classifies incoming messages into:
- `service_request`
- `enquiry`

**2. Service Request Processing**

When a customer wants to book a service, Pydantic structured output extracts:
- Customer name
- Phone number
- Service type
- Address
- Preferred date and time
- Additional details

The starting service price is retrieved from the service catalogue.

**3. Product and Service Enquiries**

For general enquiries, the chatbot uses the available product and service catalogue to generate responses. If information is unavailable, it informs the customer that the owner will get back to them.

**4. Human-in-the-Loop Approval**

Before confirming a booking, LangGraph pauses execution using `interrupt()` and waits for the owner's decision.

The owner can:
- Approve the request
- Decline the request
- Suggest another date or time
- Send a custom response

**5. Request Storage**

Requests and their corresponding statuses are stored in `data/requests.csv`.

Possible statuses:
- `approved`
- `declined`
- `rescheduled`
- `replied`

## 📁 Project Structure

```text
Karthik-Agencies-Bot/
│
├── graph.py       # LangGraph workflow and nodes
├── tools.py       # LLM, catalogues and CSV storage
├── main.py        # Command-line interface
├── data/
│   └── requests.csv
├── .env           # Groq API key
├── .gitignore
└── README.md
```

## 💬 Example Interaction

**Customer:**
> Hi, I want to book an AC repair service.

**Owner receives a request:**

```text
Name: Customer Name
Phone: 9876543210
Service: repair
Date: Tomorrow
Address: Rajahmundry
Details: AC not cooling
```

**Owner:**
```text
yes
```

**Bot:**
```text
Confirmed, Customer Name!
Repair on Tomorrow.
Service starts from Rs 500.
```

## 🔮 Future Improvements

- Integrate Django REST Framework to expose chatbot functionality through APIs.
- Build a React-based customer interface.
- Store customer and booking information in PostgreSQL.
- Add persistent conversation history.
- Integrate WhatsApp for customer interactions.
- Add real-time service availability checking.
- Introduce authentication and an owner dashboard.
- Support regional languages such as Telugu.

## 🎯 Learning Outcomes

- Building LLM-powered applications using LangChain.
- Structured output generation using Pydantic.
- Designing stateful AI workflows using LangGraph.
- Conditional routing and state management.
- Implementing Human-in-the-Loop interactions.
- Integrating Groq-hosted LLMs into Python applications.

## 👨‍💻 Author

**G Viswanadha Swamy**

Developed as a practical project to explore Agentic AI, LangChain and LangGraph through a real-world business use case.

---

*Note: Product details and service prices currently use sample data. Replace them with actual business information before production use.*
