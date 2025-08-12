# 🛠️ Setup Guide - Nomanu AI Automations

## 📋 Complete Implementation Guide

This comprehensive guide will walk you through setting up and deploying Nomanu AI automation solutions, with detailed instructions for the Real Estate Lead Flow automation.

---

## 🚀 Prerequisites

### **System Requirements**

```yaml
Platform: n8n (Cloud or Self-hosted)
Node.js: Version 16.x or higher
Memory: Minimum 4GB RAM
Storage: 20GB+ available space
Network: Stable internet connection
```

### **Required Accounts & Access**

- ✅ **Facebook Developer Account** (Business verified)
- ✅ **Facebook Business Page** (with admin access)
- ✅ **OpenAI API Account** (with billing enabled)
- ✅ **Airtable Account** (Pro plan recommended)
- ✅ **HighLevel CRM Account** (Professional plan)
- ✅ **n8n Account** (Cloud or self-hosted)

---

## 🏗️ Phase 1: Environment Setup

### **Step 1: n8n Installation & Configuration**

#### **Option A: n8n Cloud (Recommended)**

1. Visit [n8n.cloud](https://n8n.cloud) and create account
2. Choose appropriate plan (Starter or Pro)
3. Create new workflow workspace
4. Configure environment variables

#### **Option B: Self-hosted n8n**

```bash
# Install n8n globally
npm install n8n -g

# Create project directory
mkdir nomanu-ai-automations
cd nomanu-ai-automations

# Initialize n8n
n8n start

# Access at http://localhost:5678
```

### **Step 2: Environment Variables Setup**

Create `.env` file in your n8n workspace:

```env
# Facebook Configuration
FACEBOOK_PAGE_ACCESS_TOKEN=your_page_access_token_here
FACEBOOK_VERIFY_TOKEN=fb-messenger-token
FACEBOOK_PAGE_ID=your_facebook_page_id

# OpenAI Configuration
OPENAI_API_KEY=sk-your-openai-api-key-here
OPENAI_ORG_ID=org-your-organization-id

# Airtable Configuration
AIRTABLE_ACCESS_TOKEN=pat.your-airtable-token-here
AIRTABLE_BASE_ID=appUaSM4KEaYtpac4
AIRTABLE_TABLE_ID=tblIITpIWwfnKc5go

# HighLevel Configuration
HIGHLEVEL_API_KEY=your-highlevel-api-key
HIGHLEVEL_LOCATION_ID=your-location-id

# Security
WEBHOOK_SECRET=your-secure-webhook-secret
JWT_SECRET=your-jwt-secret-key
```

---

## 📱 Phase 2: Facebook Messenger Setup

### **Step 1: Create Facebook App**

1. **Go to Facebook Developers Console**

   - Visit [developers.facebook.com](https://developers.facebook.com)
   - Click "Create App" → "Business" type
   - Enter app name: "Nomanu AI Lead Bot"

2. **Configure Basic Settings**

   ```json
   {
     "app_name": "Nomanu AI Lead Bot",
     "app_domains": "your-domain.com",
     "privacy_policy_url": "https://your-domain.com/privacy",
     "terms_of_service_url": "https://your-domain.com/terms"
   }
   ```

3. **Add Messenger Product**
   - Dashboard → Add Product → Messenger
   - Configure webhook and page access

### **Step 2: Setup Webhook**

1. **Generate Webhook URL**

   ```
   https://your-n8n-instance.com/webhook/facebook-messenger
   ```

2. **Configure Webhook in Facebook**

   - Callback URL: Your webhook URL
   - Verify Token: `fb-messenger-token`
   - Subscription Fields: `messages`, `messaging_postbacks`

3. **Test Webhook Connection**
   ```bash
   curl -X GET "https://your-n8n-instance.com/webhook/facebook-messenger?hub.mode=subscribe&hub.challenge=challenge_test&hub.verify_token=fb-messenger-token"
   ```

### **Step 3: Page Access Token**

1. **Generate Token**

   - Go to Messenger Settings in Facebook App
   - Select your Facebook Page
   - Generate token and copy

2. **Test Token**
   ```bash
   curl -X GET "https://graph.facebook.com/v18.0/me?access_token=YOUR_PAGE_ACCESS_TOKEN"
   ```

---

## 🤖 Phase 3: AI Configuration

### **Step 1: OpenAI API Setup**

1. **Create OpenAI Account**

   - Visit [platform.openai.com](https://platform.openai.com)
   - Add billing information
   - Generate API key

2. **Configure Usage Limits**

   ```json
   {
     "hard_limit_usd": 100,
     "soft_limit_usd": 80,
     "model": "gpt-4-turbo",
     "max_tokens": 1000
   }
   ```

3. **Test API Connection**
   ```bash
   curl -X POST "https://api.openai.com/v1/chat/completions" \
     -H "Authorization: Bearer YOUR_API_KEY" \
     -H "Content-Type: application/json" \
     -d '{
       "model": "gpt-4-turbo",
       "messages": [{"role": "user", "content": "Test connection"}],
       "max_tokens": 50
     }'
   ```

### **Step 2: LangChain Memory Configuration**

```javascript
// Memory configuration for n8n
const memoryConfig = {
  type: "ConversationBufferWindowMemory",
  k: 50,
  returnMessages: true,
  memoryKey: "chat_history",
  sessionIdType: "customKey",
  sessionKey:
    "={{ $('Facebook Messenger Webhook').item.json.body.entry[0].messaging[0].sender.id }}",
};
```

---

## 📊 Phase 4: Database Setup

### **Step 1: Airtable Base Configuration**

1. **Create New Base**

   - Name: "Lead Management System"
   - Template: Start from scratch

2. **Create Clients Table**

   ```
   Table Name: Clients
   Fields:
   - id (Single line text, Primary)
   - Full Name (Single line text)
   - Email (Email)
   - Phone (Phone number)
   - Current Property Value (Currency)
   - Current Loan Amount (Currency)
   - Retirement Target (Annual Income) (Currency)
   - Years to Retirement (Number)
   - Estimated Growth Rate (%) (Percent)
   - Desired Number of Properties (Number)
   - Chart URL (URL)
   - PDF Link (URL)
   - Lead Score (Number)
   - Created Date (Date)
   - Status (Single select: New, Qualified, Contacted, Converted)
   ```

3. **Generate Personal Access Token**
   - Account Settings → Developer Hub
   - Create new personal access token
   - Grant access to your base

### **Step 2: HighLevel CRM Integration**

1. **API Access Setup**

   - Login to HighLevel dashboard
   - Settings → Integrations → API
   - Generate API key

2. **Configure Webhook Endpoints**
   ```json
   {
     "contact_created": "https://your-n8n-instance.com/webhook/highlevel-contact",
     "contact_updated": "https://your-n8n-instance.com/webhook/highlevel-update"
   }
   ```

---

## 🔄 Phase 5: Workflow Import & Configuration

### **Step 1: Import Lead Flow Workflow**

1. **Download Workflow File**

   - Copy `lead-flow-automation/lead-flow.json`
   - Open n8n workflow editor

2. **Import Configuration**

   - New Workflow → Import from File
   - Select `lead-flow.json`
   - Click Import

3. **Update Node Credentials**
   ```
   Nodes to Update:
   - Facebook Messenger Webhook
   - OpenAI Chat Model (2 instances)
   - Airtable node
   - HighLevel node
   - HTTP Request nodes
   ```

### **Step 2: Configure Individual Nodes**

#### **Facebook Messenger Webhook Node**

```json
{
  "path": "facebook-messenger",
  "responseMode": "responseNode",
  "httpMethod": "POST"
}
```

#### **OpenAI Nodes Configuration**

```json
{
  "model": "gpt-4-turbo",
  "temperature": 0.7,
  "maxTokens": 1000,
  "systemMessage": "Your AI agent system prompt here..."
}
```

#### **Airtable Node Configuration**

```json
{
  "operation": "upsert",
  "base": "appUaSM4KEaYtpac4",
  "table": "tblIITpIWwfnKc5go",
  "columns": {
    "mappingMode": "defineBelow",
    "matchingColumns": ["id"]
  }
}
```

---

## 🧪 Phase 6: Testing & Validation

### **Step 1: Component Testing**

#### **Test Webhook Reception**

```bash
# Send test message to Facebook page
curl -X POST "https://graph.facebook.com/v18.0/PAGE_ID/messages" \
  -H "Authorization: Bearer PAGE_ACCESS_TOKEN" \
  -d '{
    "recipient": {"id": "USER_ID"},
    "messaging_type": "RESPONSE",
    "message": {"text": "Test automation flow"}
  }'
```

#### **Test AI Processing**

1. Send message with complete lead information
2. Verify data extraction accuracy
3. Check response generation quality
4. Validate conversation memory

#### **Test Database Integration**

1. Verify Airtable record creation
2. Check HighLevel contact sync
3. Validate data field mapping
4. Test error handling

### **Step 2: End-to-End Testing**

```
Test Scenarios:
✅ Complete lead information provided
✅ Partial information scenarios
✅ Invalid data handling
✅ High-volume message processing
✅ API timeout scenarios
✅ Error recovery and retry logic
```

---

## 📈 Phase 7: Performance Optimization

### **Step 1: Response Time Optimization**

```javascript
// Optimize n8n workflow execution
const optimizationSettings = {
  maxConcurrentExecutions: 10,
  timeout: 30000,
  retryOnFail: 3,
  waitBetween: 1000,
};

// Cache frequently accessed data
const cacheConfig = {
  userProfiles: 3600, // 1 hour
  aiResponses: 1800, // 30 minutes
  apiTokens: 86400, // 24 hours
};
```

### **Step 2: Error Handling Enhancement**

```javascript
// Robust error handling
try {
  const result = await processMessage(message);
  return result;
} catch (error) {
  // Log error details
  console.error("Processing failed:", error);

  // Fallback response
  return generateFallbackResponse();
}
```

---

## 📊 Phase 8: Monitoring & Analytics

### **Step 1: Performance Tracking Setup**

```javascript
// Key metrics to monitor
const metrics = {
  responseTime: [],
  messageVolume: 0,
  errorRate: 0,
  conversionRate: 0,
  leadQuality: 0,
};

// Analytics dashboard configuration
const dashboardConfig = {
  updateInterval: 300000, // 5 minutes
  retentionPeriod: 2592000, // 30 days
  alertThresholds: {
    responseTime: 30000, // 30 seconds
    errorRate: 0.05, // 5%
    downtime: 60000, // 1 minute
  },
};
```

### **Step 2: Alert Configuration**

```yaml
Alerts:
  Email: admin@nomanuai.com
  Slack: #automation-alerts

Thresholds:
  - Response time > 30 seconds
  - Error rate > 5%
  - API quota > 80%
  - Webhook downtime > 1 minute
```

---

## 🔒 Phase 9: Security & Compliance

### **Step 1: Data Protection**

```javascript
// Data encryption configuration
const encryptionConfig = {
  algorithm: "aes-256-gcm",
  keyLength: 32,
  ivLength: 16,
};

// PII handling
const piiFields = ["email", "phone", "full_name"];
function sanitizeForLogging(data) {
  const sanitized = { ...data };
  piiFields.forEach((field) => {
    if (sanitized[field]) {
      sanitized[field] = "***REDACTED***";
    }
  });
  return sanitized;
}
```

### **Step 2: Access Control**

```yaml
Access Control:
  - Admin: Full system access
  - Operator: View and basic operations
  - Viewer: Read-only dashboard access

API Security:
  - Rate limiting: 100 requests/minute
  - IP whitelisting: Enable for production
  - Token rotation: Every 90 days
```

---

## 🚀 Phase 10: Go-Live Deployment

### **Step 1: Pre-launch Checklist**

```
Production Readiness:
✅ All environment variables configured
✅ API credentials validated and tested
✅ Database schemas created and populated
✅ Webhook endpoints verified
✅ SSL certificates installed
✅ Monitoring and alerting active
✅ Backup procedures tested
✅ Team training completed
✅ Documentation updated
✅ Support contacts established
```

### **Step 2: Deployment Process**

1. **Soft Launch** (Limited audience)

   - Enable for small user group
   - Monitor performance closely
   - Collect initial feedback

2. **Performance Validation**

   - Response time analysis
   - Error rate monitoring
   - User experience feedback

3. **Full Deployment**
   - Enable for all users
   - 24/7 monitoring active
   - Support team on standby

---

## 📞 Support & Maintenance

### **Daily Operations**

- Monitor error logs and performance metrics
- Review conversation quality and AI responses
- Check API quota usage and limits
- Validate data synchronization accuracy

### **Weekly Maintenance**

- Performance optimization review
- User feedback analysis
- Conversation flow improvements
- Security audit and updates

### **Monthly Review**

- ROI analysis and reporting
- Feature enhancement planning
- Capacity planning and scaling
- Technology stack updates

---

## ❓ Troubleshooting Guide

### **Common Issues & Solutions**

#### **Webhook Not Receiving Messages**

```bash
# Check webhook URL accessibility
curl -X GET "https://your-webhook-url.com/health"

# Verify Facebook webhook configuration
# Re-validate webhook token in Facebook Developer Console
```

#### **AI Responses Not Generated**

```bash
# Test OpenAI API connection
curl -X POST "https://api.openai.com/v1/chat/completions" \
  -H "Authorization: Bearer YOUR_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"model": "gpt-4-turbo", "messages": [{"role": "user", "content": "test"}]}'

# Check API quota and billing status
```

#### **Database Sync Issues**

```bash
# Test Airtable connection
curl -X GET "https://api.airtable.com/v0/BASE_ID/TABLE_NAME" \
  -H "Authorization: Bearer YOUR_TOKEN"

# Verify field mappings and data types
```

---

## 📚 Additional Resources

### **Documentation Links**

- [n8n Documentation](https://docs.n8n.io/)
- [Facebook Messenger Platform](https://developers.facebook.com/docs/messenger-platform/)
- [OpenAI API Documentation](https://platform.openai.com/docs/)
- [Airtable API Documentation](https://airtable.com/developers/web/api/introduction)
- [HighLevel API Documentation](https://highlevel.stoplight.io/)

### **Support Contacts**

- **Technical Support:** support@nomanuai.com
- **Emergency Hotline:** +1 (555) 123-4567
- **Implementation Support:** setup@nomanuai.com

---

_This setup guide ensures a smooth and successful implementation of your Nomanu AI automation solution. Follow each phase carefully for optimal results._
