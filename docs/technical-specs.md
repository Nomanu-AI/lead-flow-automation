# 🔧 Technical Specifications - Nomanu AI Automations

## 📋 System Architecture Overview

This document provides comprehensive technical specifications for implementing and maintaining Nomanu AI automation solutions, with detailed focus on the Real Estate Lead Flow automation system.

---

## 🏗️ Infrastructure Requirements

### **Hosting & Deployment**

```yaml
Platform: n8n Cloud / Self-hosted n8n
Minimum Requirements:
  - CPU: 2 cores
  - RAM: 4GB
  - Storage: 20GB SSD
  - Network: High-speed internet with 99.9% uptime

Recommended:
  - CPU: 4+ cores
  - RAM: 8GB+
  - Storage: 50GB+ SSD
  - Network: Redundant connections
```

### **Database Requirements**

```yaml
Primary Database: Airtable
  - Plan: Pro or Enterprise
  - API Rate Limits: 5 requests/second/base
  - Storage: Unlimited records

Secondary Systems:
  - HighLevel CRM (Professional plan)
  - Facebook Developer Account (Business verification)
  - OpenAI API (Pay-as-you-go)
```

---

## 🔌 API Integrations & Endpoints

### **Facebook Messenger Platform**

#### **Webhook Configuration**

```javascript
// Webhook URL Structure
//your-n8n-instance.com/webhook/facebook-messenger

// Required Webhook Events
https: -messages - messaging_postbacks - message_deliveries - message_reads;

// Verification Token
fb - messenger - token(configurable);
```

#### **Graph API Endpoints**

```http
# Send Message
POST https://graph.facebook.com/v18.0/{page-id}/messages
Authorization: Bearer {page-access-token}

# Get User Profile
GET https://graph.facebook.com/v18.0/{user-id}
Authorization: Bearer {page-access-token}

# Set Persistent Menu
POST https://graph.facebook.com/v18.0/{page-id}/messenger_profile
Authorization: Bearer {page-access-token}
```

### **OpenAI API Integration**

#### **Model Configuration**

```json
{
  "model": "gpt-4-turbo",
  "temperature": 0.7,
  "max_tokens": 1000,
  "top_p": 1.0,
  "frequency_penalty": 0.0,
  "presence_penalty": 0.0
}
```

#### **LangChain Memory Settings**

```json
{
  "memory_type": "ConversationBufferWindowMemory",
  "k": 50,
  "return_messages": true,
  "memory_key": "chat_history"
}
```

### **Airtable API**

#### **Base Configuration**

```json
{
  "base_id": "appUaSM4KEaYtpac4",
  "table_id": "tblIITpIWwfnKc5go",
  "table_name": "Clients",
  "api_version": "v0"
}
```

#### **Field Mappings**

```json
{
  "id": "string (unique)",
  "Full Name": "string",
  "Email": "email",
  "Phone": "phone_number",
  "Current Property Value": "currency",
  "Current Loan Amount": "currency",
  "Retirement Target (Annual Income)": "currency",
  "Years to Retirement": "number",
  "Estimated Growth Rate (%)": "percent",
  "Desired Number of Properties": "number",
  "Chart URL": "url",
  "PDF Link": "url",
  "Created Date": "datetime",
  "Lead Score": "number (calculated)"
}
```

### **HighLevel CRM API**

#### **Contact Creation**

```http
POST https://rest.gohighlevel.com/v1/contacts/
Authorization: Bearer {api-key}
Content-Type: application/json

{
  "firstName": "string",
  "lastName": "string",
  "email": "string",
  "phone": "string",
  "tags": ["new lead", "property investment"],
  "customFields": {...}
}
```

---

## 🤖 AI Agent Configuration

### **Data Extraction Agent**

#### **System Prompt**

```
[Role]
You are a data extraction AI assistant specialized in real estate lead qualification.

[Task]
Extract structured financial and personal data from conversational messages with high accuracy.

[Context]
Messages may contain incomplete information. Use inference where appropriate but mark uncertain values.

[Output Format]
Return valid JSON with the following structure:
{
  "id": "generated_unique_id",
  "full_name": "string|Not Provided",
  "email": "valid_email|Not Provided",
  "phone": "formatted_number|Not Provided",
  "current_property_value": "number|Not Provided",
  "current_loan_amount": "number|Not Provided",
  "retirement_target_annual_income": "number|Not Provided",
  "years_to_retirement": "number|Not Provided",
  "estimated_growth_rate_percent": "number|Not Provided",
  "desired_number_of_properties": "number|Not Provided",
  "confidence_score": "0.0-1.0"
}

[Validation Rules]
- Email: Must match regex pattern
- Phone: International format preferred
- Numbers: No currency symbols or commas
- Percentages: Decimal format (e.g., 7.5 not 7.5%)
```

### **Response Generation Agent**

#### **System Prompt Template**

```
[Role]
You are an AI Facebook Messenger Agent representing {company_name}, a {industry} firm.

[Brand Voice]
- Professional yet friendly
- Helpful and solution-oriented
- Clear and concise communication
- Empathetic to client needs

[Response Guidelines]
- Maximum 500 characters per message
- Use emojis sparingly but effectively
- Include clear next steps
- Personalize using extracted data
- Maintain conversation context

[Lead Qualification Logic]
IF complete_data_provided:
  - Confirm received information
  - Suggest scheduling consultation
  - Provide booking link
ELSE:
  - Request missing information politely
  - Explain why information is needed
  - Maintain engagement

[Conversation Memory]
- Maintain context across messages
- Reference previous information shared
- Avoid repeating questions
- Build rapport progressively
```

---

## 🔄 Workflow Logic & Decision Trees

### **Main Workflow Flow**

```mermaid
flowchart TD
    A[Webhook Received] --> B{Verification?}
    B -->|Valid| C[Parse Message]
    B -->|Invalid| D[Return 404]

    C --> E{Message Type?}
    E -->|Verification| F[Send Challenge]
    E -->|User Message| G[Extract Data]

    G --> H[AI Data Processing]
    H --> I{Complete Data?}

    I -->|Yes| J[Store in Airtable]
    I -->|No| K[Request Missing Info]

    J --> L[Create CRM Contact]
    L --> M[Generate Response]
    M --> N[Send to Messenger]

    K --> O[Generate Follow-up]
    O --> N

    N --> P[Log Interaction]
    P --> Q[End]
```

### **Error Handling Logic**

```mermaid
flowchart TD
    A[Process Start] --> B{API Available?}
    B -->|No| C[Queue for Retry]
    B -->|Yes| D[Execute Request]

    D --> E{Success?}
    E -->|Yes| F[Continue Workflow]
    E -->|No| G{Retry Count < 3?}

    G -->|Yes| H[Wait + Retry]
    G -->|No| I[Log Error]

    H --> D
    I --> J[Send Alert]
    J --> K[Graceful Degradation]

    C --> L[Check Queue]
    L --> M{API Restored?}
    M -->|Yes| D
    M -->|No| N[Wait 5 min]
    N --> L
```

---

## 📊 Data Flow & Processing

### **Lead Data Pipeline**

```mermaid
sequenceDiagram
    participant U as User
    participant FB as Facebook
    participant N8N as n8n Workflow
    participant AI as OpenAI
    participant AT as Airtable
    participant HL as HighLevel

    U->>FB: Send Message
    FB->>N8N: Webhook Event
    N8N->>AI: Extract Data
    AI->>N8N: Structured JSON
    N8N->>AT: Store Lead Data
    N8N->>HL: Create Contact
    N8N->>AI: Generate Response
    AI->>N8N: Personalized Message
    N8N->>FB: Send Response
    FB->>U: Deliver Message
```

### **Data Validation Rules**

```javascript
// Email Validation
const emailRegex = /^[^\s@]+@[^\s@]+\.[^\s@]+$/;

// Phone Validation (International)
const phoneRegex = /^\+?[\d\s\-\(\)]{8,15}$/;

// Currency Validation
const currencyRegex = /^\d+(\.\d{1,2})?$/;

// Percentage Validation
const percentRegex = /^(\d{1,2}(\.\d{1,2})?|100(\.0{1,2})?)$/;

// Lead Scoring Algorithm
function calculateLeadScore(data) {
  let score = 0;

  // Completeness Score (40%)
  const requiredFields = ["full_name", "email", "phone"];
  const completedRequired = requiredFields.filter(
    (field) => data[field] && data[field] !== "Not Provided"
  ).length;
  score += (completedRequired / requiredFields.length) * 40;

  // Financial Profile Score (35%)
  const financialFields = [
    "current_property_value",
    "retirement_target_annual_income",
  ];
  const completedFinancial = financialFields.filter(
    (field) => data[field] && data[field] !== "Not Provided"
  ).length;
  score += (completedFinancial / financialFields.length) * 35;

  // Engagement Score (25%)
  const messageLength = data.original_message?.length || 0;
  const engagementScore = Math.min(messageLength / 100, 1) * 25;
  score += engagementScore;

  return Math.round(score);
}
```

---

## 🔐 Security & Authentication

### **API Security**

```yaml
Authentication Methods:
  Facebook: Page Access Token (OAuth 2.0)
  OpenAI: API Key (Bearer Token)
  Airtable: Personal Access Token
  HighLevel: OAuth 2.0 + API Key

Token Management:
  - Store in secure environment variables
  - Rotate tokens every 90 days
  - Monitor for unauthorized access
  - Implement rate limiting

Webhook Security:
  - Verify Facebook signature
  - Use HTTPS only
  - Implement IP whitelisting
  - Add request timeout limits
```

### **Data Protection**

```javascript
// Data Encryption (in transit)
const encryptionConfig = {
  protocol: "TLS 1.3",
  cipher: "AES-256-GCM",
  key_exchange: "ECDHE",
  authentication: "RSA-PSS",
};

// Data Sanitization
function sanitizeInput(input) {
  return input
    .replace(/<script\b[^<]*(?:(?!<\/script>)<[^<]*)*<\/script>/gi, "")
    .replace(/[<>]/g, "")
    .trim();
}

// PII Handling
const piiFields = ["email", "phone", "full_name"];
function logSecurely(data) {
  const sanitized = { ...data };
  piiFields.forEach((field) => {
    if (sanitized[field]) {
      sanitized[field] = "***REDACTED***";
    }
  });
  console.log(sanitized);
}
```

---

## 📈 Performance Optimization

### **Response Time Targets**

```yaml
Webhook Response: < 5 seconds
Database Write: < 2 seconds
AI Processing: < 10 seconds
Total User Response: < 15 seconds
Uptime Target: 99.9%
```

### **Scaling Configuration**

```javascript
// Rate Limiting
const rateLimits = {
  facebook_api: 200, // requests per hour
  openai_api: 3000, // tokens per minute
  airtable_api: 300, // requests per minute
  highlevel_api: 100, // requests per minute
};

// Queue Management
const queueConfig = {
  max_concurrent: 10,
  retry_attempts: 3,
  retry_delay: 5000, // milliseconds
  queue_timeout: 30000,
};

// Caching Strategy
const cacheConfig = {
  conversation_memory: "1 hour",
  user_profiles: "24 hours",
  ai_responses: "30 minutes",
  api_responses: "5 minutes",
};
```

---

## 🧪 Testing & Quality Assurance

### **Unit Testing**

```javascript
// Test Data Extraction
describe("Data Extraction", () => {
  test("extracts complete lead information", () => {
    const message = "Hi, I'm John Doe, email john@test.com...";
    const result = extractLeadData(message);

    expect(result.full_name).toBe("John Doe");
    expect(result.email).toBe("john@test.com");
    expect(result.confidence_score).toBeGreaterThan(0.8);
  });

  test("handles incomplete information gracefully", () => {
    const message = "I'm interested in property investment";
    const result = extractLeadData(message);

    expect(result.full_name).toBe("Not Provided");
    expect(result.confidence_score).toBeLessThan(0.5);
  });
});

// Test Response Generation
describe("Response Generation", () => {
  test("generates appropriate response for complete data", () => {
    const leadData = { full_name: "John", email: "john@test.com" };
    const response = generateResponse(leadData);

    expect(response).toContain("John");
    expect(response).toContain("calendly");
    expect(response.length).toBeLessThan(500);
  });
});
```

### **Integration Testing**

```yaml
Test Scenarios:
  - Facebook webhook verification
  - Complete lead journey (end-to-end)
  - Error handling and recovery
  - API timeout scenarios
  - Data validation edge cases
  - Memory persistence across conversations
  - Rate limiting behavior

Load Testing:
  - Concurrent user limit: 100 users
  - Message volume: 1000 messages/hour
  - Response time under load
  - Database performance
  - API rate limit handling
```

---

## 📋 Deployment Checklist

### **Pre-deployment**

- [ ] Environment variables configured
- [ ] API credentials validated
- [ ] Database schema created
- [ ] Webhook endpoints tested
- [ ] SSL certificates installed
- [ ] Rate limiting configured
- [ ] Monitoring tools setup
- [ ] Backup procedures tested

### **Go-live**

- [ ] Facebook webhook verified
- [ ] Test message flow completed
- [ ] All integrations confirmed
- [ ] Error logging active
- [ ] Performance monitoring enabled
- [ ] Support team notified

### **Post-deployment**

- [ ] 24-hour monitoring
- [ ] Performance metrics review
- [ ] Error rate analysis
- [ ] User feedback collection
- [ ] Optimization opportunities identified

---

## 🔧 Maintenance & Support

### **Monitoring Dashboards**

```yaml
Key Metrics:
  - Message volume per hour
  - Response time percentiles
  - Error rates by component
  - API quota usage
  - Lead conversion rates
  - User satisfaction scores

Alert Thresholds:
  - Response time > 30 seconds
  - Error rate > 5%
  - API quota > 80%
  - System downtime > 1 minute
```

### **Maintenance Schedule**

```yaml
Daily:
  - Review error logs
  - Check API quotas
  - Monitor response times

Weekly:
  - Performance optimization
  - User feedback review
  - Conversation flow analysis

Monthly:
  - Security audit
  - Token rotation
  - Capacity planning
  - Feature updates

Quarterly:
  - Full system review
  - Architecture optimization
  - Cost analysis
  - Technology updates
```

---

_This technical specification ensures robust, scalable, and maintainable automation solutions for enterprise-grade implementations._
