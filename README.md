# GradProV3 - Event Management System

## Overview
A comprehensive event management system built with ASP.NET Core, featuring user management, event creation, place management, and Stripe payment integration.

## Features

### Core Features
- **User Management**: Role-based authentication (Admin, User, Service Provider)
- **Event Management**: Create, edit, and manage events with ticketing
- **Place Management**: Venue management with location coordinates
- **Ticket System**: Multiple ticket types with quantity management
- **File Uploads**: Support for images and documents

### Stripe Integration
- **Automatic Product Creation**: Stripe products and prices are automatically created when:
  - Creating new ticket types for events
  - Creating new places
  - Updating existing ticket types or places
- **Payment Processing**: Integrated checkout sessions for ticket and place purchases
- **Customer Management**: Stripe customer creation and management

## Stripe Endpoints

### Ticket Types
- `POST /api/stripe/ticket-types` - Create Stripe product and price for ticket types
- Automatically called when creating/updating ticket types in events

### Places
- `POST /api/stripe/places` - Create Stripe product and price for places
- Automatically called when creating/updating places

### Checkout
- `POST /api/stripe/checkout/session` - Create payment checkout session
- `GET /api/stripe/payment/success` - Verify payment success

## Database Schema

### TicketType
- `StripeProductId` (nullable) - Stripe product identifier
- `StripePriceId` (nullable) - Stripe price identifier

### Place
- `StripeProductId` (nullable) - Stripe product identifier
- `StripePriceId` (nullable) - Stripe price identifier

## Setup
1. Configure Stripe API keys in `appsettings.json`
2. Run database migrations
3. Ensure Stripe services are registered in `Program.cs`

## Usage
The system automatically handles Stripe integration when creating or updating ticket types and places. No manual intervention required for basic payment setup.