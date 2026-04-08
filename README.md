# 🏥 CareConnect — Healthcare Shopify Platform

[![Shopify](https://img.shields.io/badge/Shopify-2.0-7AB55E?logo=shopify)](https://www.shopify.com/)
[![Status](https://img.shields.io/badge/Status-Production-green)]()
[![Users](https://img.shields.io/badge/Users-500%2B-blue)]()
[![Support](https://img.shields.io/badge/Support%20Time-40%25%20Reduction-brightgreen)]()

---

## 📹 Live Demo Video

[![Demo Video](https://img.shields.io/badge/Watch%20Demo-Loom-83C7F5?style=for-the-badge&logo=loom)](https://www.loom.com/share/your-video-link)

> *Click above to watch 3-min walkthrough of the platform*

---

## 📸 Screenshots

| Homepage | Product Page | Appointment Booking |
|----------|--------------|---------------------|
| *[Add screenshot]* | *[Add screenshot]* | *[Add screenshot]* |

| Prescription Upload | Order Tracking | Admin Dashboard |
|---------------------|----------------|-----------------|
| *[Add screenshot]* | *[Add screenshot]* | *[Add screenshot]* |

---

## 📋 Project Overview

**CareConnect** is a fully customized healthcare e-commerce platform built on **Shopify 2.0** for a healthcare provider serving 500+ daily customers.

### 🎯 Business Impact

| Metric | Result |
|--------|--------|
| Support response time | ⬇️ **40% reduction** |
| Appointment bookings | ⬆️ **70% increase** |
| Cart abandonment | ⬇️ **16% reduction** |
| Customer satisfaction | ⬆️ **4.2 → 4.7/5** |

---

## ⚡ Key Features Implemented

### Custom Shopify Features

| Feature | How It Works |
|---------|---------------|
| **Doctor Appointment Booking** | Custom Liquid section with Metafields storing availability |
| **Prescription Upload** | Custom file uploader using Shopify AJAX API |
| **Automated Reminders** | Shopify Flow + Email for appointment reminders |
| **Medication Refills** | Shopify Subscriptions integration |
| **Real-time Order Tracking** | Shopify Order Status API + custom tracking page |

### Custom Code Written

```liquid
<!-- Custom Appointment Form Section -->
{% schema %}
{
  "name": "Doctor Appointment",
  "settings": [
    {"type": "text", "id": "doctor_name", "label": "Doctor Name"},
    {"type": "select", "id": "specialty", "options": [...]}
  ]
}
{% endschema %}
