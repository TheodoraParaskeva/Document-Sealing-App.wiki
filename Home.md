## # Welcome to the Document-Sealing-App wiki!

# 📄 Document Sealing App Overview:

The Document Sealing App streamlines and automates the process of submitting and managing document sealing requests. It is designed to improve operational efficiency and minimise the risk of human error.
The solution consists of the following components:

Canvas App: Provides a user-friendly interface for submitting sealing requests and viewing related data.
SharePoint List: Stores submitted documents and associated metadata, which is accessed and updated via the Canvas App.
Power Automate Flow: Orchestrates the sealing process by triggering actions such as sending approval requests and notifications to relevant internal stakeholders through Outlook. This integrated approach ensures a consistent, traceable, and efficient sealing workflow.

### 📄 Document Sealing App – Functional Overview:

The Document Sealing App is designed to streamline the submission, approval, and tracking of document sealing requests. It integrates several Microsoft 365 components to deliver a seamless and efficient user experience:

* Canvas App: Enables users to enter request details with built-in field validation to ensure data accuracy. It also includes a search feature allowing users to find existing requests by ID, Name, or Address.

* Power Automate Flow: Manages the approval workflow by triggering actions based on user submissions. It sends notifications and approval requests to relevant stakeholders via Outlook and Microsoft Teams.

* SharePoint List: Serves as the central repository for all submitted requests. Each list item stores both metadata and associated documents uploaded through the Canvas App.

This solution enhances operational efficiency, improves data integrity, and ensures transparency across the document sealing process.

### 🧩 What is a Canvas App?

* A Canvas App is one of the two main types of apps available in Microsoft Power Platform’s Power Apps. It is a low-code development tool that allows users to build custom applications with minimal coding, while still offering powerful functionality and flexibility.

* Unlike Model-driven Apps, Canvas Apps provide a high level of design freedom, enabling developers to lay out the user interface exactly as they envision. Using Power Apps Studio, a drag-and-drop development environment, users can quickly create feature-rich apps by placing controls, connecting to data sources, and configuring logic — all without writing traditional code.

* Canvas Apps support integration with multiple data sources, such as SharePoint, Dataverse, SQL, Excel, and more. While they can be built without code, they also support Power Fx, a formula-based language that allows developers to implement advanced logic and tailor the app to specific business needs.
This combination of flexibility, ease of use, and extensibility makes Canvas Apps ideal for building tailored solutions that meet unique organisational requirements.

# 🧩 Document Sealing Application – Components Overview

The Document Sealing application is composed of several integrated elements within the Microsoft Power Platform, each playing a key role in delivering a seamless and automated sealing process:

* Canvas App: The front-end interface used by staff to submit sealing requests. It includes field validation and search functionality to ensure accurate data entry and easy retrieval of existing records.

* Power Automate Cloud Flow: This flow manages the approval process by triggering actions based on user submissions. It sends notifications and approval requests to internal stakeholders via Outlook and Microsoft Teams.

* SharePoint List: Acts as the central data store for all submitted requests. Each item in the list represents a sealing request and can include associated documents uploaded through the Canvas App.

* Connection References: These define and manage the connections between the app, flow, and data sources, ensuring secure and consistent access to services like SharePoint, Outlook, and Teams.

<img width="757" height="316" alt="image" src="https://github.com/user-attachments/assets/a8ac31ef-cbea-4477-abbb-a3b626a5ca52" />

### 📱 Document Sealing App – User Screens

The app includes several screens designed to guide users through the sealing request process:

* Home – Main navigation screen.
* AddRecordsScreen – Submit new requests with field validation.
* DetailScreen1 – View full request details.
* SuccessScreen – Confirmation of successful submission.
* Search – Find existing requests by ID, Name, or Address.

<img width="933" height="430" alt="image" src="https://github.com/user-attachments/assets/69091221-55aa-410d-900e-461b97a3270e" />

### 📝 Add Record Screen
The Add Record Screen is split into two forms:

* Form1 – Sealing Application
* Form2_1 – Instructions to Business Services

Mandatory fields are marked with a red asterisk (*). The Submit button becomes active once all required fields are completed. The button’s OnSelect property contains the logic that triggers the submission process.

<img width="963" height="430" alt="image" src="https://github.com/user-attachments/assets/8336cc1a-6684-4e6e-9e0d-5eadc50da101" />

### 📅 Date Field Logic
* The Date Field in the Document Sealing App is automatically populated with today’s date. This prevents users from submitting requests retroactively. The logic is implemented using an If statement, as shown in the figure below.

<img width="1004" height="429" alt="image" src="https://github.com/user-attachments/assets/6c3caf87-fb1d-4757-ab4a-e0672c77865e" />

### 🔘 Multi-Select Fields
* The ‘Entities’ and ‘Document Type’ fields in the app allow users to select multiple options, enabling flexible input for requests. This functionality is illustrated in the figure below.

<img width="1010" height="435" alt="image" src="https://github.com/user-attachments/assets/4eddb23d-a00b-4e77-aaca-e077ca9864cd" />

### 🔢 Cost Centre Field
* The ‘Cost Centre’ field only accepts numeric input (0–9) and is limited to six digits, reflecting the format used in real-life cost centre codes. This ensures consistency and prevents invalid entries.

<img width="1004" height="435" alt="image" src="https://github.com/user-attachments/assets/3d21207a-a5fa-4fb3-83a3-8e2eacbf58ae" />

### 🛠️ Field Logic and Conditional Visibility

* The Cost Centre field uses an If statement to enforce validation, requiring exactly six digits:
If(Len(DataCardValue74_1.Text)<6, "Please enter 6 numbers", "")

* The following fields are hidden by default and only become visible when the user selects ‘Post’ or ‘Courier’ from the ‘How to Send’ dropdown:

* Business Name
* Business Phone Number
* Postal Address

This logic ensures accurate data entry and a dynamic user experience based on the selected delivery method.

<img width="1004" height="431" alt="image" src="https://github.com/user-attachments/assets/dab937a1-1d46-4b51-80e6-832b5520e1ee" />

### 🔧 Field Logic and File Uploads

The following If statement controls the visibility of fields based on the ‘How to Send’ selection:
If(DataCardValue28_1.Selected.Value = "Post", true, If(DataCardValue28_1.Selected.Value = "Courier", true, false))

* This ensures that Business Name, Business Phone Number, and Postal Address are only shown when 'Post' or 'Courier' is selected.

* The Attachments field allows users to upload up to 10 files, with a maximum total size of 1GB.

<img width="1004" height="435" alt="image" src="https://github.com/user-attachments/assets/0e7ee257-71cd-404a-8451-3992a6a1be5f" />

### 🟢 Success Screen
* Displays a confirmation message indicating the Sealing request was successfully submitted.

### 🔍 Search Screen
Provides dynamic search functionality with four key components:

* 📝 Search Box – captures the user's query
* 🖼️ Results Gallery – displays matching records
* ➡️ Drill Icon ( > ) – opens detailed view of a record
* 🔙 Back Button – returns to the previous screen

<img width="1004" height="437" alt="image" src="https://github.com/user-attachments/assets/edda346c-c575-47c0-aae3-d855182bdf39" />

### ☁️ Cloud Flow Automation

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

### 📄 Sealing Completion Process

The Sealing process concludes when a Governance Team member sends the documents from DocuSign to two internal signatories. The SharePoint List is then updated.

If documents are to be couriered or posted:

* A copy is sent to Business Services via an approval action
* A Business Services team member enters courier details into the notification
* These details are written back to the SharePoint List


<img width="525" height="594" alt="image" src="https://github.com/user-attachments/assets/bc89b988-4a68-4283-b55a-950a841d7c9d" />

This marks the end of the Cloud Flow process.
