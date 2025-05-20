
## Overview
The Emergency Campaign Management System enables orphanages to create urgent fundraising campaigns and donors to contribute through secure payment processing. It features campaign lifecycle management, Stripe payment integration, automated notifications, and scheduled campaign expiration checks.

## Models

### EmergencyCampaign
Represents an urgent fundraising initiative.
- **Attributes:**
  - `id`: Unique identifier (auto-generated)
  - `orphanage`: Associated orphanage (many-to-one)
  - `title`: Campaign name
  - `description`: Detailed purpose
  - `type`: Donation category (FOOD, MEDICAL, SHELTER, etc.)
  - `targetAmount`: Fundraising goal
  - `currentAmount`: Collected funds
  - `deadline`: Campaign end date/time
  - `isActive`: Status flag
  - `createdAt`: Timestamp of creation (auto-set)

### EmergencyDonation
Records individual contributions to campaigns.
- **Attributes:**
  - `id`: Unique identifier (auto-generated)
  - `donor`: Contributing user (many-to-one)
  - `campaign`: Associated campaign (many-to-one)
  - `amount`: Donation value
  - `donationDate`: Contribution timestamp
  - `paymentIntentId`: Stripe payment reference

## DTOs (Data Transfer Objects)

### EmergencyDonationRequest
Used for payment processing.
- **Fields:**
  - `amount`: Donation value in cents
  - `currency`: Payment currency (e.g., "usd")
  - `campaignId`: Target campaign ID
  - `donorEmail`: Contributor's email

### StripeResponse
Contains payment gateway details.
- **Fields:**
  - `sessionId`: Stripe checkout identifier
  - `url`: Payment page URL
  - `status`: Transaction state

### EmergencyCampaignResponseDTO
Campaign data transfer object.
- **Fields:**
  - All EmergencyCampaign fields formatted for API responses

### EmergencyDonationResponseDTO
Donation data transfer object.
- **Fields:**
  - All EmergencyDonation fields formatted for API responses

## Services

### EmergencyService
Core business logic for campaign management.
- **Key Methods:**
  - `createCampaign()`: Registers new emergency campaign
  - `getActiveCampaigns()`: Lists available campaigns
  - `processDonation()`: Records contributions
  - `handleSuccessfulDonation()`: Updates campaign totals
  - `sendDonationNotification()`: Emails receipt to donor
  - `sendEmergencyAlertToAllUsers()`: Broadcasts urgent messages
  - `createPaymentIntent()`: Prepares Stripe transaction
  - `checkExpiredCampaigns()`: Scheduled status updates
  - `getOrphanageCampaigns()`: Retrieves owner-specific campaigns

### EmergencyStripeService
Handles payment processing integration.
- **Key Methods:**
  - `createDonationSession()`: Initiates Stripe checkout
  - Handles webhook callbacks for payment verification

## Controllers

### EmergencyController
Main API endpoint for campaign operations.
- **Endpoints:**
  - `POST /HopeConnect/api/emergency/campaigns`: Creates new campaign (ORPHANAGE_OWNER)
  - `GET /HopeConnect/api/emergency/campaigns`: Lists active campaigns
  - `POST /HopeConnect/api/emergency/campaigns/{campaignId}/donate`: Processes donation
  - `GET /HopeConnect/api/emergency/my-campaigns`: Shows owner's campaigns (ORPHANAGE_OWNER)
  - `POST /HopeConnect/api/emergency/alerts`: Sends emergency alerts (ADMIN)
  - `POST /HopeConnect/api/emergency/campaigns/check-expired`: Manual campaign expiration check

### EmergencyDonationStripeController
Handles Stripe payment flow.
- **Endpoints:**
  - `POST /emergency/checkout`: Creates payment session
  - `GET /emergency/success`: Successful payment handler
  - `GET /emergency/cancel`: Cancelled payment handler

## Workflows

### Campaign Creation
1. ORPHANAGE_OWNER submits campaign details
2. System validates and stores new campaign
3. Campaign appears in active listings

### Donation Process
1. DONOR selects campaign and amount
2. System creates Stripe payment session
3. Donor completes payment via Stripe
4. System verifies and records transaction
5. Campaign totals update automatically
6. Donor receives email confirmation

### Campaign Expiration
1. Scheduled job checks deadlines daily
2. Expired campaigns are deactivated
3. Orphanage owner receives summary email
4. Campaign disappears from active listings

## Security Features
- Role-based access control:
  - `ORPHANAGE_OWNER`: Create/manage own campaigns
  - `DONOR`: Contribute to active campaigns
  - `ADMIN`: Send emergency alerts
- JWT authentication for all endpoints
- Payment intent validation prevents fraud
- Sensitive operations require authentication

## Scheduled Tasks
- Daily at 9 AM: `checkExpiredCampaigns()`
  - Identifies passed deadlines
  - Updates campaign statuses
  - Notifies owners
  - Maintains system cleanliness

## Email Notifications
- Donation receipts to contributors
- Campaign expiration notices to owners
- Emergency alerts to all donors
- System uses dedicated EmailSenderService

## Payment Processing
- Stripe integration handles:
  - Credit/debit card payments
  - Secure transaction processing
  - Payment intent validation
  - Receipt generation
- Amounts processed in smallest currency unit (cents)
- Supports multiple currencies