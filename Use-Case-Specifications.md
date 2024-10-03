
* • The goals of the customers are to generate tickets, process payment, and remove a
* vehicle.
* • The employee will manage the parking spots, authenticate users, generate reports, and process payments.
* • The payment system will process payments.
* • The Parking garage system will manage the parking spaces, calculate fees, remove a
* vehicle, authenticate users, and generate reports
* • The primary actors include customers, employees, the parking system, and the
* parking garage system

## 1.Ticket generation use Case
* **Use Case ID:** UC1
* **Use Case Name:** Ticket generation:
* **Primary Actor:** Employee or Customer
* **Preconditions:** The user must be authenticated, and the spot for parking needs to be present.
* **Postconditions:** ticket generation, and the system designates the spot as occupied.

**Basic Flow**
1. The clients enter the garage.
2. The system checks in real time the parking spot availability.
3. The client is assigned a parking spot, and a ticket is generated.
4. The user can view from the GUI the details of the ticket.
* **Alternate Flows:**
* • The client is notified if the garage is full in case no parking spots are present.
* **Exceptions:**
* • Invalid spot number
* **Related Use Cases:** UC3


## 2. Parking Spot Assignment Use Case
* **Use Case ID:** UC2
* **Use Case Name:** Parking Spot assignment
* **Primary Actor:** Employee, Customer
* **Preconditions:** The client is in the parking garage, has logged in to the system, and there is an unoccupied parking spot
* **Postconditions:** The client is assigned a parking spot, and a ticket is generated with a timestamp

**Basic Flow:**
1.he clients enter the garage.
2. The system checks in real time the parking spot availability.
3. The client is assigned a parking spot, and a ticket is generated.
4. The status is changed to occupied.
5. The customer views a printed ticket.
6. The user can view from the GUI the details of the ticket.
* **Alternate Flows:** 
* • There are no spots available, and an error is recorded during ticket
* generation, prompting the process to restart.
* **Exceptions:** System failure
* **Related Use Cases:** UC3 and UC5

## 3. Payment Processing Use Case
* **Use Case ID:** UC3
* **Use Case Name:** Payment Processing
* **Primary Actor:** Employee, Customer
* **Preconditions:**
* • The client wants to remove the car
* • The ticket has all the relevant details, and the parking fee is computed
* **Postconditions:** The fee is paid, and the transaction is logged in. The spot is marked
* unoccupied. The revenue is updated.

**Basic Flow:**
1. The clients pay for the tickets using their preferred mode.
2. The fee is computed based on the duration of the vehicle in the parking lot.
3. The payment is processed using the method used to pay for the fee.
4. The status of the parking spot is updated
5. The client receives a payment receipt.
* **Alternate Flows:** Lack of funds
* **Exceptions:**system failure
* **Related Use Cases:** UC2

## 4. Report Generation Use Case
* **Use Case ID:** UC4
* **Use Case Name:** Generating reports
* **Primary Actor:**System Admin
* **Preconditions:**
* • Admin logs to the system
* • Monthly data is available
* **Postconditions:**
* • A comprehensive report is provided

**Basic Flow:**
1. The administrator logs into the system.
2. They generate reports, either a report on the availability of parking spaces or a
revenue report.
3. The data is retrieved in the form of a text file.
4. The report is generated.
* **Extensions or Alternate Flows:** No data is selected
* **Exceptions:** Corruption of data
* **Related Use Cases:** UC2 and UC5


## 5. Car Removal Use Case
* **Use Case ID:** UC5
* **Use Case Name:** Removing car from the spot
* **Primary Actor:** Employee, Customer
* **Preconditions:**
* • There is a valid ticket, and associated fees are paid.
* **Postconditions:**
* • The assigned parking spot is no longer occupied
* • The client has exited the garage.

**Basic Flow:**
1. The client offers a parking ticket to the machine or staff
2. The details of the ticket are retrieved by the system
3. The fees are computed, and the client pays
4. The spot is automatically updated to unoccupied.
* **Alternate Flows:**
* **Exceptions:** Lost tickets requiring manual input
* **Related Use Cases:** UC2 and UC4




