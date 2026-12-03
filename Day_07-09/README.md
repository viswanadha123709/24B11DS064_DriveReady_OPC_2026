
# Karthik Agencies - AC Sales & Service Bot

A command-line assistant for **Karthik Agencies (Air Conditioners Sales & Service, T Nagar, Rajahmundry)**, built with **LangGraph** and a **Groq-hosted LLM**.

Customers type in plain English. The bot either books a service (after the owner's decision) or answers product and service questions.

## Features

- **Service Requests:** Handles installation, repair, gas refilling, AMC, and uninstallation.
- **LLM-based Extraction:** Extracts customer name, phone number, service type, address, date, and additional details from messages.
- **Owner Approval:** The graph pauses and allows the owner to:
  - `yes` – Approve the request.
  - `no` – Decline the request.
  - `reschedule <new date>` – Propose another time.
  - Custom text – Send a personalized reply to the customer.
- **Product Enquiries:** Answers questions about products, specifications, prices, and services using the catalogue.
- **CSV Records:** Saves every handled request in `data/requests.csv` with its status (approved, declined, rescheduled, replied).

## How It Works

```text
Customer Message
       |
   classify
       |
       |----------------------|
       |                      |
    enquiry              service_request
       |                      |
 answer_enquiry             sales
       |                (Extract Details)
       |                      |
       |                owner_approval
       |                 (Pause for Owner)
       |                      |
       |             |--------|--------|----------|
       |             |        |        |          |
       |           approve  decline reschedule owner_reply
       |             |        |        |          |
       |             |--------|--------|----------|
       |                      |
       |                  save to CSV
       |                      |
       |----------------------|
                  |
                Reply
```

## Project Structure

| File | Purpose |
|---|---|
| `app.py` | Terminal loop: customer input, owner prompt, replies, and error handling. |
| `graph.py` | LangGraph workflow: intent classification, extraction, owner approval, and outcomes. |
| `tools.py` | LLM setup, `SERVICES` prices, `PRODUCTS` catalogue, and `save_request()`. |
| `requirements.txt` | Python dependencies. |
| `.env.example` | Template for the API key. |
| `.gitignore` | Keeps `.env`, `.venv/`, caches, and customer data out of Git. |

## Setup

### Requirements

- Python 3.10 or newer.
- Groq API key.

### 1. Clone the Repository

```bash
git clone <your-repository-url>
cd <project-folder>
```

### 2. Create and Activate Virtual Environment

```bash
python -m venv .venv
```

**Windows:**
```bash
.venv\Scripts\activate
```

**Linux / macOS:**
```bash
source .venv/bin/activate
```

### 3. Install Dependencies

```bash
pip install -r requirements.txt
```

### 4. Configure API Key

Get a free API key from [Groq Console](https://console.groq.com/).

Copy `.env.example` to `.env` and add your API key:

```env
GROQ_API_KEY=your_key_here
```

### 5. Run the Application

```bash
python app.py
```

Type `quit` to exit the application.

## Example Session

### Service Request

```text
Customer (or 'quit'): Hi, I'm Ravi, my AC needs repair this Sunday morning, T Nagar. 9876543210

OWNER, new request: Ravi (9876543210) · repair · this Sunday morning · T Nagar · -

yes / no / reschedule <new date> / or type a reply:
reschedule Monday 11am

Bot: Hi Ravi, we are not available at your time. Can we do Monday 11am instead? Reply to confirm.
```

### Product Enquiry

```text
Customer (or 'quit'): Price of 1.5 ton 5 star inverter AC?

Bot: The Split AC 1.5 Ton 5 Star Inverter is Rs 44,000 and is in stock.
```

## Customisation

### 1. Prices and Services

Edit the `SERVICES` dictionary in `tools.py`.

If you add a new service, also add it to the `service` `Literal` in `graph.py`.

### 2. Products and Specifications

Edit the `PRODUCTS` catalogue in `tools.py`.

Enquiry answers are generated only from this catalogue. The existing values are samples, so replace them with your actual stock and prices.

### 3. LLM Model

Change the model name in `tools.py` inside:

```python
ChatGroq(model="your_model_name")
```

## Current Limitations

- Owner and customer share one terminal.
- Approvals are stored in memory using `InMemorySaver`. Pending requests are lost when the program stops.
- Dates are stored as written by the customer, without checking actual availability.
- A rescheduled request is saved, but customer confirmation is not yet handled.
- Each message is handled independently; multi-turn conversation memory is not implemented.

## Future Improvements

- [ ] Telegram or website frontend using the same LangGraph workflow.
- [ ] Persistent checkpointer (SQLite) so the owner can respond later.
- [ ] Handle customer confirmation after a reschedule offer.
- [ ] Implement service slot and availability checking.
- [ ] Add multi-turn conversation memory.
- [ ] Add a customer and owner dashboard.

## Tech Stack

- **Language:** Python
- **LLM:** Groq
- **LLM Framework:** LangChain
- **Workflow Orchestration:** LangGraph
- **Data Storage:** CSV
- **Environment Management:** Python Virtual Environment and `.env`

---

**Karthik Agencies - AC Sales & Service Bot**

Simplifying AC service bookings and customer enquiries through AI.
