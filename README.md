# README.md

## Portfolio Contact Automation with n8n & Lovable

## 📌 Project Title

**Automated Portfolio Contact System**

## 📝 Short Description

This project showcases an end-to-end **contact form automation system** built for a personal portfolio. The system allows visitors to submit messages through a portfolio website and automatically:

* Sends the message to email (Gmail)
* Stores the data in Google Sheets
* Returns a success response back to the frontend

The frontend is built using **Lovable**, while the backend automation is handled by **n8n**.

---

## 🌐 Live Access

![Portfolio Screenshot](/img/portfolio.png)
* **Portfolio Website:** [https://mwlanaz.lovable.app](https://mwlanaz.lovable.app)
* **Automation Backend (n8n):** [https://yolooaster.app.n8n.cloud](https://yolooaster.app.n8n.cloud)

---

## ⚙️ Tech Stack

* **Frontend:** Lovable
* **Backend Automation:** n8n
* **Email Service:** Gmail
* **Database / Logging:** Google Sheets
* **API Communication:** HTTP POST (JSON)

---

## 🔄 System Flow

1. User fills out the Contact Form on the portfolio website
2. Frontend sends a POST request (JSON) to n8n Webhook
3. n8n processes the data
4. Message is:

   * Sent to Gmail
   * Saved to Google Sheets
5. n8n returns a success response
6. Frontend displays a success message to the user

---

## 📩 API Request Format

```json
{
  "name": "Yoloo",
  "email": "yolooaster@gmail.com",
  "phone": "081234567890",
  "message": "Halo, saya tertarik untuk bekerja sama."
}
```

---

## 📤 API Response Format

```json
{
  "success": true,
  "message": "Thank you for reaching out! Your message has been successfully sent."
}
```

---

## 🖼️ Screenshots

### n8n Workflow

![Workflow Screenshot](/img/workflow.png)

### Testing Postman

![Testing Screenshot](/img/testing.png)


### Google Spreadsheet (Stored Messages)

![Spreadsheet Screenshot](/img/spreadsheet.png)


### Gmail Notificationimage.png

![Gmail Screenshot](/img/gmail.png)

---

## ✅ Features

* Production-ready webhook integration
* Clean JSON-based API communication
* Automatic email notifications
* Data logging to Google Sheets
* Real-time success feedback to frontend

---

## 🚀 Purpose

This project demonstrates practical skills in:

* Frontend–backend integration
* Workflow automation
* API design & handling
* No-code/low-code tools (Lovable & n8n)

Designed as a **professional portfolio showcase** for real-world automation use cases.

---

## 📬 Contact

For collaboration or inquiries, please use the contact form on the portfolio website.
