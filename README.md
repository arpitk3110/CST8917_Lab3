## Demo Video Link :  https://youtu.be/6NtjE6OParM

# FleetBook Booking Processing System (CST8917 Lab 3)

This lab implements a serverless booking processing system using Azure services including Service Bus, Logic Apps, and Azure Functions. The system evaluates booking requests, determines availability, and routes results based on booking status.

## Overview

The goal of this lab is to design and implement a serverless workflow that processes booking requests using Azure cloud services.

The system performs the following steps:
- Receives booking requests from a Service Bus queue
- Decodes and parses incoming messages
- Calls an Azure Function to evaluate booking availability
- Applies conditional logic based on the result
- Sends confirmation emails
- Publishes results to a Service Bus topic
- Routes messages to different subscriptions using filters

This architecture demonstrates event-driven design and serverless integration.

## Architecture

The system is built using the following Azure components:

- **Azure Service Bus**
  - Queue: `booking-queue`
  - Topic: `booking-results`
  - Subscriptions: Confirmed and Rejected

- **Azure Logic App**
  - Orchestrates the workflow
  - Processes messages and applies conditions

- **Azure Function**
  - Evaluates booking requests
  - Determines availability and pricing

### Workflow

1. Message arrives in Service Bus queue
2. Logic App is triggered
3. Message is decoded (base64 → JSON)
4. Booking request is parsed
5. Azure Function is called
6. Function returns booking result
7. Logic App checks status:
   - If confirmed → send confirmation email + publish message
   - If rejected → send rejection email + publish message
8. Topic subscriptions filter messages based on status

## Architecture

The system is built using the following Azure components:

- **Azure Service Bus**
  - Queue: `booking-queue`
  - Topic: `booking-results`
  - Subscriptions: Confirmed and Rejected

- **Azure Logic App**
  - Orchestrates the workflow
  - Processes messages and applies conditions

- **Azure Function**
  - Evaluates booking requests
  - Determines availability and pricing

### Workflow

1. Message arrives in Service Bus queue
2. Logic App is triggered
3. Message is decoded (base64 → JSON)
4. Booking request is parsed
5. Azure Function is called
6. Function returns booking result
7. Logic App checks status:
   - If confirmed → send confirmation email + publish message
   - If rejected → send rejection email + publish message
8. Topic subscriptions filter messages based on status


## Azure Function

The Azure Function (`check-booking`) evaluates booking requests and returns a decision based on vehicle availability and pricing.

### Responsibilities:
- Validates booking input
- Searches fleet data for available vehicles
- Selects the best matching vehicle
- Calculates total rental cost 
- Returns a structured response indicating whether the booking is confirmed or rejected

### Key Features:
- Uses mock fleet data to simulate real-time availability
- Implements pricing logic 
- Applies basic business rules for booking approval

### Sample Output (Confirmed Booking)

```text
Your booking has been confirmed!

Booking ID: BK-0005
Customer: james andy
Vehicle: V004 truck
Location: Ottawa
Dates: 2026-03-29 to 2026-04-08
Estimated Total: 585

Reason: Vehicle V004 (truck) available in Ottawa — 31000 km, $65/day

Thank you for choosing FleetBook!

```


---

##  Logic App Workflow

```markdown

The Logic App orchestrates the entire process.

### Steps:

1. **Trigger**
   - Service Bus queue trigger

2. **Decode Message**
   - Converts base64 message to readable JSON

3. **Parse Booking Request**
   - Extracts booking details

4. **Call Azure Function**
   - Sends booking data to function

5. **Parse Function Response**
   - Converts response into structured data

6. **Condition**
   - Checks if status = confirmed

7. **True Branch (Confirmed)**
   - Send confirmation email
   - Publish message to topic

8. **False Branch (Rejected)**
   - Send rejection email
   - Publish message to topic

```

## Service Bus Configuration

### Queue
- `booking-queue`
- Used to receive booking requests

### Topic
- `booking-results`
- Used to publish booking outcomes

### Subscriptions

| Subscription | Filter |
|-------------|--------|
| confirmed-sub | Label = confirmed |
| rejected-sub | Label = rejected |

These filters ensure messages are routed correctly based on booking status.

## Testing

The system was tested using multiple booking scenarios:

### Confirmed Booking
- Valid vehicle type and location
- Result: Booking confirmed
- Message routed to confirmed subscription

### Rejected Booking
- No available vehicles
- Result: Booking rejected
- Message routed to rejected subscription

### Verification
- Logic App run history checked
- Emails successfully sent
- Topic subscriptions showed correct message counts