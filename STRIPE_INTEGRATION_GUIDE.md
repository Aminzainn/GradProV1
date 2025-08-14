# Stripe Integration Guide for Frontend Developers

## Overview
This guide explains how to integrate with the updated Stripe endpoints in the GradProV3 backend. The system now automatically creates Stripe products and prices when creating ticket types and places.

## Base URL
```
https://your-api-domain.com/api/stripe
```

## Automatic Stripe Integration

### What Happens Automatically
When you create or update **ticket types** or **places** through the respective endpoints, the backend automatically:
1. Creates a Stripe product
2. Creates a Stripe price
3. Stores the `StripeProductId` and `StripePriceId` in the database

**No additional API calls needed for basic setup!**

## Endpoints Reference

### 1. Create Stripe Customer
**Endpoint:** `POST /api/stripe/customers`

**Use Case:** When a user first provides payment information

**Request Body:**
```json
{
  "email": "user@example.com",
  "name": "User Name",
  "token": "tok_xxx" // From Stripe.js
}
```

**Response:**
```json
{
  "CustomerId": "cus_xxx"
}
```

### 2. Create Ticket Type Product (Automatic)
**Endpoint:** `POST /api/stripe/ticket-types`

**Note:** This is called automatically by the backend when creating ticket types. You don't need to call this directly.

**Request Body:** (for reference only)
```json
{
  "name": "VIP Ticket",
  "price": 100.00,
  "eventId": 123
}
```

**Response:**
```json
{
  "ProductId": "prod_xxx",
  "PriceId": "price_xxx"
}
```

### 3. Create Place Product (Automatic)
**Endpoint:** `POST /api/stripe/places`

**Note:** This is called automatically by the backend when creating places. You don't need to call this directly.

**Request Body:** (for reference only)
```json
{
  "location": "Downtown Hall",
  "placeTypeName": "Hall",
  "maxAttendees": 500,
  "price": 2000.00
}
```

**Response:**
```json
{
  "ProductId": "prod_xxx",
  "PriceId": "price_xxx"
}
```

### 4. Create Checkout Session
**Endpoint:** `POST /api/stripe/checkout/session`

**Use Case:** When a user wants to purchase tickets or book a place

**Request Body:**
```json
{
  "priceId": "price_xxx", // From the ticket type or place
  "quantity": 2,
  "customerEmail": "user@example.com",
  "domainUrl": "https://yourdomain.com"
}
```

**Response:**
```json
{
  "SessionId": "cs_test_xxx",
  "SessionUrl": "https://checkout.stripe.com/pay/cs_test_xxx"
}
```

### 5. Customer Portal
**Endpoint:** `POST /api/stripe/customer-portal`

**Use Case:** Let users manage their payment methods and view invoices

**Request Body:**
```json
{
  "customerId": "cus_xxx",
  "returnUrl": "https://yourdomain.com/account"
}
```

**Response:**
```json
{
  "url": "https://billing.stripe.com/session/xxx"
}
```

### 6. Payment Success Verification
**Endpoint:** `GET /api/stripe/payment/success?sessionId=cs_test_xxx`

**Use Case:** Verify payment after Stripe redirects back to your site

**Response:**
```json
{
  "Status": "paid",
  "ReservationId": 123,
  "Amount": 200.00
}
```

## Frontend Integration Flow

### For Ticket Purchases

1. **User selects tickets** → Your frontend shows available ticket types
2. **User clicks "Buy Tickets"** → Your frontend calls the checkout session endpoint
3. **Redirect to Stripe** → Use the returned `SessionUrl`
4. **Payment completion** → Stripe redirects to your success URL
5. **Verify payment** → Call the payment success endpoint to confirm

### For Place Bookings

1. **User selects a place** → Your frontend shows place details
2. **User clicks "Book Place"** → Your frontend calls the checkout session endpoint
3. **Redirect to Stripe** → Use the returned `SessionUrl`
4. **Payment completion** → Stripe redirects to your success URL
5. **Verify payment** → Call the payment success endpoint to confirm

## Frontend Code Examples

### JavaScript/TypeScript

```typescript
// Create checkout session for tickets
async function createTicketCheckout(ticketTypeId: number, quantity: number, userEmail: string) {
  try {
    // First, get the ticket type to get the StripePriceId
    const ticketType = await fetch(`/api/events/ticket-types/${ticketTypeId}`);
    const ticketData = await ticketType.json();
    
    // Create checkout session
    const response = await fetch('/api/stripe/checkout/session', {
      method: 'POST',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify({
        priceId: ticketData.stripePriceId,
        quantity: quantity,
        customerEmail: userEmail,
        domainUrl: window.location.origin
      })
    });
    
    const session = await response.json();
    
    // Redirect to Stripe Checkout
    window.location.href = session.SessionUrl;
  } catch (error) {
    console.error('Error creating checkout session:', error);
  }
}

// Handle payment success
async function handlePaymentSuccess(sessionId: string) {
  try {
    const response = await fetch(`/api/stripe/payment/success?sessionId=${sessionId}`);
    const paymentData = await response.json();
    
    if (paymentData.Status === 'paid') {
      // Payment successful - update UI, show confirmation, etc.
      console.log('Payment successful!', paymentData);
    }
  } catch (error) {
    console.error('Error verifying payment:', error);
  }
}
```

### React Example

```jsx
import { useState } from 'react';

function TicketPurchase({ ticketType }) {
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
    <div>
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

## Error Handling

All endpoints return errors in this format:
```json
{
  "error": "Error message here"
}
```

Common error scenarios:
- **Invalid data**: Check request body format
- **Stripe errors**: Network issues, invalid API keys, etc.
- **Database errors**: Connection issues, constraint violations

## Testing

### Test Mode
- Use Stripe test keys for development
- Test with Stripe's test card numbers
- Monitor Stripe dashboard for test transactions

### Test Cards
- **Success**: 4242 4242 4242 4242
- **Decline**: 4000 0000 0000 0002
- **3D Secure**: 4000 0025 0000 3155

## Security Notes

1. **Never handle card details** on your frontend
2. **Always use Stripe.js** for secure token generation
3. **Validate all inputs** before sending to backend
4. **Use HTTPS** in production
5. **Implement proper authentication** for all payment endpoints

## Support

For issues with:
- **Backend integration**: Check the backend logs and Stripe dashboard
- **Frontend integration**: Verify API calls and response handling
- **Stripe-specific issues**: Consult Stripe documentation and support

## Next Steps

1. **Implement Stripe.js** on your frontend
2. **Set up webhook handling** for payment events (optional but recommended)
3. **Add payment history** to user accounts
4. **Implement subscription billing** if needed
5. **Add analytics** for payment tracking 