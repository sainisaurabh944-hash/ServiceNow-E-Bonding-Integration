# ServiceNow E-Bonding Integration Using Scripted REST API

## Overview

This project demonstrates **E-Bonding integration between two ServiceNow instances** using **Scripted REST API and Outbound REST Message**.

When an **Incident is created in Instance-1**, a **new Incident is automatically created in Instance-2** with the same details.

This integration is commonly used when two organizations or two ServiceNow environments need to synchronize incidents automatically.

---

## Integration Architecture

Instance-1 acts as the **Sender** and Instance-2 acts as the **Receiver**.

Flow:

1. Incident created in **Instance-1**
2. **Business Rule** triggers after insert
3. **Outbound REST Message** sends incident data
4. **Scripted REST API** receives request in Instance-2
5. New **Incident record is created in Instance-2**

---

## Data Fields Synced

The following fields are passed from Instance-1 to Instance-2:

| Field             | Description                    |
| ----------------- | ------------------------------ |
| Short Description | Incident summary               |
| Description       | Detailed description           |
| Caller ID         | User who reported the incident |
| Priority          | Incident priority              |

---

## Technologies Used

* ServiceNow
* Scripted REST API
* Outbound REST Message
* Business Rule
* GlideRecord
* JSON

---

## Step 1 – Scripted REST API (Receiver Instance)

Create a **Scripted REST API** in Instance-2.

Navigation:

System Web Services → Scripted REST APIs → New

configuration:

| Field  | Value                    |
| ------ | ------------------------ |
| Name   | CreateIncident           |
| API ID | createIncident           |
<img width="1360" height="593" alt="image" src="https://github.com/user-attachments/assets/0ae7d31a-42f7-4241-af16-7721979dcaa4" />

Create a resource:

| Field         | Value           |
| ------------- | --------------- |
| Method        | POST            |
| Relative Path | /CreateInc      |

<img width="1353" height="728" alt="image" src="https://github.com/user-attachments/assets/80ac6da9-36fc-40cc-8de5-2c7d64ee72b1" />


### Scripted REST API Script

```javascript

(function process( /*RESTAPIRequest*/ request, /*RESTAPIResponse*/ response) {

    var body = request.body.data;
    var inc = new GlideRecord('incident');
    inc.initialize();
    inc.short_description = body.short_description;
    inc.description = body.description;
    inc.priority = body.priority;
    inc.caller_id = body.caller_id;
    var incident_id = inc.insert();
    response.setBody({
        incident: incident_id
    });
    response.setStatus(200);

})(request, response);
```

API Endpoint:

```
https://dev206560.service-now.com/api/1900216/createincident/CreateInc
```

---

## Step 2 – Outbound REST Message (Sender Instance)

Create an **Outbound REST Message** in Instance-1.

Navigation:

System Web Services → Outbound → REST Message → New

Configuration:

| Field    | Value                         |
| -------- | ----------------------------- |
| Name     | Replicate Incident            |
| Endpoint | https://dev206560.service-now.com/api/1900216/createincident/CreateInc  |

<img width="1356" height="679" alt="image" src="https://github.com/user-attachments/assets/f34357c9-0303-461f-89cd-c4a521ac8c89" />


HTTP Method: **POST**

Headers:

```
Content-Type: application/json
Accept: application/json
```

Request Body:

```json
{
"short_description":"${short_description}",
"description":"${description}",
"priority":"${priority}",
"caller_id":"${caller_id}"
}
```
<img width="1362" height="680" alt="image" src="https://github.com/user-attachments/assets/530da2aa-91d6-4753-928f-2dacbb993ce2" />

Authentication:
Use **Basic Authentication** with credentials of Instance-2.

---

## Step 3 – Business Rule (Trigger Integration)

Create a **Business Rule** on the **Incident table in Instance-1**.

Configuration:

| Field  | Value    |
| ------ | -------- |
| Table  | Incident |
| When   | Before   |
| Insert | True     |

<img width="1357" height="636" alt="image" src="https://github.com/user-attachments/assets/4bbe821a-f349-4e10-ae0a-959e3d6565f7" />

### Business Rule Script

```javascript
(function executeRule(current, previous /*null when async*/ ) {

    var request = new sn_ws.RESTMessageV2('Replicate Incident', 'POST inc');
    var payload = {
        short_description: current.short_description + '',
        description: current.description + '',
        priority: current.priority + '',
        caller_id: current.caller_id + ''
    };

    request.setRequestHeader("Content-Type", "application/json");
    request.setRequestBody(JSON.stringify(payload));
    var response = request.execute();
    current.work_notes = response.getBody();

})(current, previous);
```

---

## Example JSON Request

```json
{
"short_description": "Email issue",
"description": "User unable to send email",
"priority": "2",
"caller_id": "6816f79cc0a8016401c5a33be04be441"
}
```

---

## Expected Result

1. Incident created in **Instance-1**

<img width="1353" height="679" alt="image" src="https://github.com/user-attachments/assets/f2bffc9b-60b8-44c2-8aca-24df20c6faef" />

2. REST API triggered automatically
3. Scripted REST API receives data
4. New Incident created in **Instance-2**

<img width="1365" height="675" alt="image" src="https://github.com/user-attachments/assets/cdee147c-bae9-4a96-ac86-f962a48c3e0a" />


Both instances now contain the same incident information.

---

## Use Cases

* Incident synchronization between organizations
* Managed service provider integrations
* Cross-platform ticket synchronization
* Multi-instance ServiceNow environments

---

## Key Learning Outcomes

* ServiceNow REST integrations
* Scripted REST API development
* Outbound REST Message configuration
* Incident E-Bonding architecture
* JSON request and response handling

---

## Author

### Saurabh
ServiceNow Developer

