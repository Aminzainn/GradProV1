# Stripe API Documentation

## Overview
This document provides comprehensive documentation for all Stripe endpoints in the GradProV3 backend. These endpoints handle payment processing, customer management, and product/price creation for events, ticket types, and places.

**Base URL:** `/api/stripe`

---

## Table of Contents
1. [Customer Management](#customer-management)
2. [Product & Price Creation](#product--price-creation)
3. [Checkout Sessions](#checkout-sessions)
4. [Customer Portal](#customer-portal)
5. [Payment Verification](#payment-verification)
6. [Error Handling](#error-handling)
7. [Integration Examples](#integration-examples)

---

## Customer Management

### Create Stripe Customer
**Endpoint:** `POST /api/stripe/customers`

**Description:** Creates a new customer in Stripe with payment method information.

**Use Case:** When a user first provides payment information or when you need to store customer details for future transactions.

**Request Body:**
```json
{
  "email": "user@example.com",
  "name": "John Doe",
  "token": "tok_visa" // Stripe payment token from frontend
}
```

**Request Fields:**
| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `email` | string | ✅ | Customer's email address |
| `name` | string | ✅ | Customer's full name |
| `token` | string | ✅ | Stripe payment token (from Stripe.js) |

**Response (Success - 200):**
```json
{
  "CustomerId": "cus_1234567890abcdef"
}
```

**Response Fields:**
| Field | Type | Description |
|-------|------|-------------|
| `CustomerId` | string | Stripe customer identifier for future use |

**Error Response (400):**
```json
{
  "error": "Invalid customer data."
}
```

**Notes:**
- The `token` is generated on the frontend using Stripe.js after collecting card details
- Store the returned `CustomerId` for future operations
- This endpoint is typically called once per user

---

## Product & Price Creation

### Create Event Product
**Endpoint:** `POST /api/stripe/events`

**Description:** Creates a Stripe product and price for an event.

**Use Case:** When you want to make an event purchasable through Stripe.

**Request Body:**
```json
{
  "name": "Summer Music Festival 2024",
  "description": "A fantastic outdoor music festival",
  "price": 150.00,
  "eventDate": "2024-08-15T18:00:00Z",
  "venue": "Central Park",
  "metadata": {
    "category": "music",
    "organizer": "EventPro Inc"
  }
}
```

**Request Fields:**
| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `name` | string | ✅ | Event name |
| `description` | string | ✅ | Event description |
| `price` | decimal | ✅ | Price in USD (e.g., 150.00) |
| `eventDate` | DateTime | ✅ | Event date and time |
| `venue` | string | ❌ | Event venue/location |
| `metadata` | object | ❌ | Additional custom data |

**Response (Success - 200):**
```json
{
  "ProductId": "prod_1234567890abcdef",
  "PriceId": "price_1234567890abcdef"
}
```

**Response Fields:**
| Field | Type | Description |
|-------|------|-------------|
| `ProductId` | string | Stripe product identifier |
| `PriceId` | string | Stripe price identifier |

**Notes:**
- Price is automatically converted to cents for Stripe
- Metadata includes event date and venue automatically
- Currency is set to USD by default

---

### Create Ticket Type Product
**Endpoint:** `POST /api/stripe/ticket-types`

**Description:** Creates a Stripe product and price for a specific ticket type.

**Use Case:** Automatically called by the backend when creating ticket types. Frontend developers typically don't call this directly.

**Request Body:**
```json
{
  "name": "VIP Ticket",
  "price": 250.00,
  "eventId": 123
}
```

**Request Fields:**
| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `name` | string | ✅ | Ticket type name |
| `price` | decimal | ✅ | Ticket price in USD |
| `eventId` | integer | ✅ | Associated event ID |

**Response (Success - 200):**
```json
{
  "ProductId": "prod_1234567890abcdef",
  "PriceId": "price_1234567890abcdef"
}
```

**Notes:**
- This endpoint is called automatically when creating ticket types
- Metadata includes event ID and ticket type classification
- Use the returned `PriceId` for checkout sessions

---

### Create Place Product
**Endpoint:** `POST /api/stripe/places`

**Description:** Creates a Stripe product and price for a venue/place.

**Use Case:** Automatically called by the backend when creating places. Frontend developers typically don't call this directly.

**Request Body:**
```json
{
  "location": "Downtown Conference Center",
  "placeTypeName": "Conference Hall",
  "maxAttendees": 500,
  "price": 2000.00
}
```

**Request Fields:**
| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `location` | string | ✅ | Place name/location |
| `placeTypeName` | string | ✅ | Type of venue |
| `maxAttendees` | integer | ✅ | Maximum capacity |
| `price` | decimal | ✅ | Rental price in USD |

**Response (Success - 200):**
```json
{
  "ProductId": "prod_1234567890abcdef",
  "PriceId": "price_1234567890abcdef"
}
```

**Notes:**
- This endpoint is called automatically when creating places
- Metadata includes place type, capacity, and location
- Use the returned `PriceId` for checkout sessions

---

## Checkout Sessions

### Create Checkout Session
**Endpoint:** `POST /api/stripe/checkout/session`

**Description:** Creates a Stripe Checkout session for payment processing.

**Use Case:** When a user wants to purchase tickets or book a place.

**Request Body:**
```json
{
  "priceId": "price_1234567890abcdef",
  "quantity": 2,
  "customerEmail": "user@example.com",
  "domainUrl": "https://yourdomain.com"
}
```

**Request Fields:**
| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `priceId` | string | ✅ | Stripe price ID from product creation |
| `quantity` | integer | ✅ | Number of items to purchase |
| `customerEmail` | string | ✅ | Customer's email address |
| `domainUrl` | string | ✅ | Your website's domain for redirects |

**Response (Success - 200):**
```json
{
  "SessionId": "cs_test_1234567890abcdef",
  "SessionUrl": "https://checkout.stripe.com/pay/cs_test_1234567890abcdef"
}
```

**Response Fields:**
| Field | Type | Description |
|-------|------|-------------|
| `SessionId` | string | Checkout session identifier |
| `SessionUrl` | string | URL to redirect user for payment |

**Redirect URLs:**
- **Success:** `{domainUrl}/payment/success?session_id={CHECKOUT_SESSION_ID}`
- **Cancel:** `{domainUrl}/payment/cancelled`

**Notes:**
- Redirect the user to `SessionUrl` to complete payment
- Stripe handles all payment processing securely
- Session ID is used for payment verification

---

## Customer Portal

### Create Customer Portal Session
**Endpoint:** `POST /api/stripe/customer-portal`

**Description:** Creates a session for the Stripe Customer Portal.

**Use Case:** Let users manage their payment methods, view invoices, and update billing information.

**Request Body:**
```json
{
  "customerId": "cus_1234567890abcdef",
  "returnUrl": "https://yourdomain.com/account"
}
```

**Request Fields:**
| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `customerId` | string | ✅ | Stripe customer identifier |
| `returnUrl` | string | ✅ | URL to return to after portal session |

**Response (Success - 200):**
```json
{
  "url": "https://billing.stripe.com/session/1234567890abcdef"
}
```

**Response Fields:**
| Field | Type | Description |
|-------|------|-------------|
| `url` | string | Customer portal session URL |

**Notes:**
- Redirect users to the returned URL
- Users can manage payment methods, view invoices, etc.
- Session expires after a period of inactivity

---

## Payment Verification

### Verify Payment Success
**Endpoint:** `GET /api/stripe/payment/success`

**Description:** Verifies payment status after successful checkout.

**Use Case:** Called after Stripe redirects to your success URL to confirm payment and get transaction details.

**Query Parameters:**
| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `sessionId` | string | ✅ | Checkout session ID from Stripe |

**Request Example:**
```
GET /api/stripe/payment/success?sessionId=cs_test_1234567890abcdef
```

**Response (Success - 200):**
```json
{
  "Status": "paid",
  "ReservationId": 123,
  "Amount": 300.00
}
```

**Response Fields:**
| Field | Type | Description |
|-------|------|-------------|
| `Status` | string | Payment status (e.g., "paid", "pending") |
| `ReservationId` | integer | Internal reservation identifier |
| `Amount` | decimal | Total amount paid in USD |

**Error Response (400):**
```json
{
  "error": "Payment not found."
}
```

**Notes:**
- Call this endpoint after Stripe redirects to your success URL
- Use the response to update your application state
- Handle different payment statuses appropriately

---

## List Products

### Get All Stripe Products
**Endpoint:** `GET /api/stripe/events`

**Description:** Retrieves all active Stripe products (events, ticket types, places).

**Use Case:** Get a list of all available products for display or management purposes.

**Request:** No request body required

**Response (Success - 200):**
```json
[
  {
    "id": "prod_1234567890abcdef",
    "name": "Summer Music Festival 2024",
    "description": "A fantastic outdoor music festival",
    "active": true,
    "metadata": {
      "eventDate": "2024-08-15",
      "venue": "Central Park"
    }
  }
]
```

**Notes:**
- Returns up to 100 active products
- Products include events, ticket types, and places
- Use metadata for additional product information

---

## Error Handling

### Error Response Format
All endpoints return errors in a consistent format:

```json
{
  "error": "Error message description"
}
```

### Common HTTP Status Codes
| Status | Description |
|--------|-------------|
| 200 | Success |
| 400 | Bad Request (validation errors, Stripe errors) |
| 401 | Unauthorized (authentication required) |
| 404 | Not Found |
| 500 | Internal Server Error |

### Common Error Scenarios
1. **Invalid Data**: Missing required fields or invalid format
2. **Stripe Errors**: Network issues, invalid API keys, rate limits
3. **Database Errors**: Connection issues, constraint violations
4. **Authentication Errors**: Missing or invalid authorization headers

---

## Integration Examples

### Complete Ticket Purchase Flow

```javascript
// 1. User selects tickets
const ticketType = {
  id: 123,
  name: "VIP Ticket",
  price: 250.00,
  stripePriceId: "price_1234567890abcdef"
};

// 2. Create checkout session
async function purchaseTickets(quantity) {
  try {
    const response = await fetch('/api/stripe/checkout/session', {
      method: 'POST',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify({
        priceId: ticketType.stripePriceId,
        quantity: quantity,
        customerEmail: user.email,
        domainUrl: window.location.origin
      })
    });
    
    const session = await response.json();
    
    // 3. Redirect to Stripe Checkout
    window.location.href = session.SessionUrl;
  } catch (error) {
    console.error('Error creating checkout session:', error);
  }
}

// 4. Handle payment success (in your success page)
async function handlePaymentSuccess() {
  const urlParams = new URLSearchParams(window.location.search);
  const sessionId = urlParams.get('session_id');
  
  if (sessionId) {
    try {
      const response = await fetch(`/api/stripe/payment/success?sessionId=${sessionId}`);
      const paymentData = await response.json();
      
      if (paymentData.Status === 'paid') {
        // Payment successful - show confirmation
        showSuccessMessage(`Payment successful! Amount: $${paymentData.Amount}`);
      }
    } catch (error) {
      console.error('Error verifying payment:', error);
    }
  }
}
```

### React Component Example

```jsx
import { useState } from 'react';

function TicketPurchase({ ticketType, user }) {
  const [quantity, setQuantity] = useState(1);
  const [loading, setLoading] = useState(false);

  const handlePurchase = async () => {
    setLoading(true);
    try {
      const response = await fetch('/api/stripe/checkout/session', {
        method: 'POST',
        headers: { 'Content-Type': 'application/json' },
        body: JSON.stringify({
          priceId: ticketType.stripePriceId,
          quantity: quantity,
          customerEmail: user.email,
          domainUrl: window.location.origin
        })
      });
      
      const session = await response.json();
      window.location.href = session.SessionUrl;
    } catch (error) {
      console.error('Purchase error:', error);
    } finally {
      setLoading(false);
    }
  };

  return (
    <div className="ticket-purchase">
      <h3>{ticketType.name}</h3>
      <p>Price: ${ticketType.price}</p>
      <input 
        type="number" 
        value={quantity} 
        onChange={(e) => setQuantity(parseInt(e.target.value))}
        min="1"
        max={ticketType.quantity}
      />
      <button onClick={handlePurchase} disabled={loading}>
        {loading ? 'Processing...' : `Buy ${quantity} Ticket(s)`}
      </button>
    </div>
  );
}
```

---

## Security Considerations

### Frontend Security
1. **Never handle card details** directly - always use Stripe.js
2. **Validate all inputs** before sending to backend
3. **Use HTTPS** in production environments
4. **Implement proper authentication** for all payment endpoints

### Backend Security
1. **Stripe API keys** are stored securely in configuration
2. **Input validation** on all endpoints
3. **Error messages** don't expose sensitive information
4. **Rate limiting** should be implemented for production

---

## Testing

### Test Mode
- Use Stripe test keys for development
- Test with Stripe's test card numbers
- Monitor Stripe dashboard for test transactions

### Test Card Numbers
| Card Type | Number | Description |
|-----------|--------|-------------|
| Visa | 4242 4242 4242 4242 | Successful payment |
| Visa | 4000 0000 0000 0002 | Declined payment |
| Visa | 4000 0025 0000 3155 | 3D Secure required |

---

## Support & Troubleshooting

### Common Issues
1. **Invalid Price ID**: Ensure the price ID exists and is active
2. **Authentication Errors**: Check authorization headers and user roles
3. **Stripe Errors**: Verify Stripe API keys and account status
4. **Network Issues**: Check internet connectivity and API endpoint availability

### Debugging Tips
1. **Check browser console** for JavaScript errors
2. **Monitor network requests** in browser dev tools
3. **Review backend logs** for detailed error information
4. **Verify Stripe dashboard** for transaction status

### Getting Help
- **Backend Issues**: Check application logs and Stripe dashboard
- **Frontend Issues**: Verify API calls and response handling
- **Stripe Issues**: Consult Stripe documentation and support

---

## Version Information
- **API Version**: 1.0
- **Last Updated**: August 2024
- **Stripe API Version**: Latest stable
- **Backend Framework**: ASP.NET Core 6.0+

---

This documentation covers all Stripe endpoints in your GradProV3 backend. For additional questions or clarifications, refer to the Stripe official documentation or contact your backend development team. 