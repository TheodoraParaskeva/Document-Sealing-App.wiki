# Welcome to the Document-Sealing-App wiki!

**_Important Note_**

**_This example is provided for informational and inspirational purposes only. It demonstrates one possible approach for integrating a Canvas App with a SharePoint List, including generating a unique reference and mapping data back to SharePoint._**

**_No Warranty or Support_**
**_This solution is offered as-is, without any guarantee of functionality, reliability, or ongoing support._**

**_Intended Use_**
**_The goal is to give users ideas and guidance so they can create their own versions tailored to their specific requirements and organizational standards._**


# 📄 Document Sealing App Overview:

The Document Sealing App is designed to streamline the submission, approval, and tracking of document sealing requests. It integrates several Microsoft 365 components to deliver a seamless and efficient user experience:

* Canvas App: Enables users to enter request details with built-in field validation to ensure data accuracy. It also includes a search feature allowing users to find existing requests by ID, Name, or Address.

* Power Automate Flow: Manages the approval workflow by triggering actions based on user submissions. It sends notifications and approval requests to relevant stakeholders via Outlook and Microsoft Teams.

* SharePoint List: Serves as the central repository for all submitted requests. Each list item stores both metadata and associated documents uploaded through the Canvas App.

* Connection References: These define and manage the connections between the app, flow, and data sources, ensuring secure and consistent access to services like SharePoint, Outlook, and Teams.

_This solution enhances operational efficiency, improves data integrity, and ensures transparency across the document sealing process._


<img width="757" height="316" alt="image" src="https://github.com/user-attachments/assets/a8ac31ef-cbea-4477-abbb-a3b626a5ca52" />

## Canvas App:

### 📱 Screen Navigation

The app includes several screens designed to guide users through the sealing request process:

1. Home – Main navigation screen:

<img width="1427" height="422" alt="image" src="https://github.com/user-attachments/assets/d3aaf293-f052-472d-b771-4c8e5ba21cfc" />

2. 📝 AddRecordsScreen – Submit new requests with field validation.

The Add Record Screen is split into two forms:

* Form1 – Sealing Application
* Form2 – Instructions to Business Services

Mandatory fields are marked with a red asterisk (*). The Submit button becomes active once all required fields are completed. The button’s OnSelect property contains the logic that triggers the submission process.

<img width="512" height="317" alt="image" src="https://github.com/user-attachments/assets/82568a5c-3964-4f21-8099-17ddd1b14596" />

3. DetailScreen – View full request details:

📅 Date Field Logic:
* The Date Field in the Document Sealing App is automatically populated with today’s date. This prevents users from submitting requests retroactively. The logic is implemented using an If statement, as shown in the figure below.

🔘 Multi-Select Fields:
* The ‘Entities’ and ‘Document Type’ fields in the app allow users to select multiple options, enabling flexible input for requests. This functionality is illustrated in the figure below.

🔢 Cost Centre Field:
* The ‘Cost Centre’ field only accepts numeric input (0–9) and is limited to six digits, reflecting the format used in real-life cost centre codes. This ensures consistency and prevents invalid entries.

🛠️ Field Logic and Conditional Visibility:
* The Cost Centre field uses an If statement to enforce validation, requiring exactly six digits.
* The following fields are hidden by default and only become visible when the user selects ‘Post’ or ‘Courier’ from the ‘How to Send’ dropdown:
* Business Name
* Business Phone Number
* Postal Address
This logic ensures accurate data entry and a dynamic user experience based on the selected delivery method.

🔧 Field Logic and File Uploads:
* This ensures that Business Name, Business Phone Number, and Postal Address are only shown when 'Post' or 'Courier' is selected.
* The Attachments field allows users to upload up to 10 files, with a maximum total size of 1GB.

<img width="584" height="362" alt="image" src="https://github.com/user-attachments/assets/c8ee6c2d-1e5b-4582-be12-1ad07544dcfb" />

4. 🟢 SuccessScreen – Confirmation of successful submission.

* Displays a confirmation message indicating the Sealing request was successfully submitted.

<img width="509" height="178" alt="image" src="https://github.com/user-attachments/assets/08f6107d-e703-4e0e-aa7c-9de1d5654c6d" />

5. 🔍 Search – Find existing requests by ID, Name, or Address.

Provides dynamic search functionality with four key components:

* 📝 Search Box – captures the user's query
* 🖼️ Results Gallery – displays matching records
* ➡️ Drill Icon ( > ) – opens detailed view of a record
* 🔙 Back Button – returns to the previous screen

<img width="512" height="70" alt="image" src="https://github.com/user-attachments/assets/5523636a-d741-44fc-9d40-487b77af3ce2" />

## ☁️ Cloud Flow Automation:

* A cloud flow automatically triggers processes such as updating the SharePoint List and initiating approvals. The flow is activated when a new entry is added to the SharePoint List.

<img width="736" height="775" alt="image" src="https://github.com/user-attachments/assets/0da8b9dc-1438-4c45-bdd7-b849e6eeed67" />

### ⚙️ Cloud Flow Actions
The Cloud Flow includes several automated steps to:

* Update the SharePoint list item
* Fetch associated attachments for approval
* Send notifications used later in the flow

<img width="509" height="632" alt="image" src="https://github.com/user-attachments/assets/c3d684a7-b4ad-47f4-93db-b19f0bf0f388" />

<img width="510" height="634" alt="image" src="https://github.com/user-attachments/assets/c97653ab-d4ae-4ce2-90ed-d3efdeb0f323" />

### 🔄 Conditional Logic in Cloud Flow
The Cloud Flow includes conditional controls that guide the process based on the outcome of the approval:

**✅ If Approved:**

* Updates the SharePoint List with approval details (e.g., approver’s name, approval date, request status)
Proceeds to the next action

**❌ If Rejected:**

* Sends an email notification to the requestor
* Updates the SharePoint List to reflect rejection
* Ends the process

<img width="1004" height="522" alt="image" src="https://github.com/user-attachments/assets/1ebcbdd4-db8f-439e-8e65-9f7084d489ab" />

**📄 Sealing Completion Process**

The Sealing process concludes when a Governance Team member sends the documents from DocuSign to two internal signatories. The SharePoint List is then updated.

If documents are to be couriered or posted:

* A copy is sent to Business Services via an approval action
* A Business Services team member enters courier details into the notification
* These details are written back to the SharePoint List


<img width="525" height="594" alt="image" src="https://github.com/user-attachments/assets/bc89b988-4a68-4283-b55a-950a841d7c9d" />

This marks the end of the Cloud Flow process.

## SharePoint Integration:

### 📂 Data Storage and Integration:
The application leverages a SharePoint List as its primary data repository. This list acts as a structured database where all records related to the document sealing process are stored. When a user interacts with the Canvas App and submits the required information:

### 📝 Data Capture:
The application collects all input fields and validates them within the Canvas interface.

### 🔑 Unique Reference Generation:
Upon successful submission, the system automatically generates a unique reference ID. This ID serves as the key identifier for the record, ensuring traceability and simplifying future lookups.

### 🔗 Data Mapping to SharePoint
All captured data, along with the generated reference, is then written back to the designated SharePoint List. This ensures:

### ✅ Centralised storage for easy access and reporting:
Integration with other Microsoft 365 services for workflows, automation, and auditing.

<img width="1695" height="700" alt="image" src="https://github.com/user-attachments/assets/e984fc64-9615-44db-9ad2-b3f0b7159093" />

### SharePoint Integration logic within the Canvas App - placed in the search function:

This logic first sorts the SharePoint list by the Date column in descending order so the most recent entries appear first. It then filters the sorted data to include only records from the current year (where the Date is greater than or equal to January 1 of the current year). Additionally, it applies a search condition: if the search box is empty, all current-year records are shown; otherwise, it returns only those records where the entered text matches any of the following fields—Full Name, Ref No 3, or Address. This ensures users see the latest, relevant records while supporting flexible keyword-based searching across multiple fields.

### Power Fx Logic:

Filter(
    Sort(
        'Enter SharePoint List',
        Date,
        SortOrder.Descending
    ),
    Date >= Date(
        Year(Today()),
        1,
        1
    ) && (IsBlank(textInputSearch_7.Text) || textInputSearch_7.Text in 'Full Name' || textInputSearch_7.Text in 'Ref No 3' || textInputSearch_7.Text in Address)
)

_**All references related to Notting Hill Genesis have been removed from the solution file code contained in the repository.**_