<h1 align="center">♻️ Eco World Recycling: E-Waste Management System</h1>
<p align="center"><b>A system design for collecting, tracking and recycling electronic waste responsibly.</b></p>
<p align="center">
  <img src="https://img.shields.io/badge/Type-Academic%20Project-16a34a?style=for-the-badge" alt="Academic project" />
  <img src="https://img.shields.io/badge/Docs-Report%20%2B%20ER%20Diagram-0f766e?style=for-the-badge" alt="Docs" />
</p>

---

## 🌍 Why
Old phones, laptops and appliances often end up in landfill. **Eco World Recycling** is a management system that helps people hand over e-waste easily and helps the recycling team track every item from pickup to safe recycling.

## 🧩 Main modules
- **Users**: register and request an e-waste pickup
- **Pickup requests**: schedule, assign and track collections
- **E-waste items**: log each item by category, condition and weight
- **Recycling centres**: receive items and update processing status
- **Admin dashboard**: overview of requests, collected items and recycling progress

## 🗂️ Data model (ER overview)
```mermaid
erDiagram
    USER ||--o{ PICKUP_REQUEST : places
    PICKUP_REQUEST ||--|{ EWASTE_ITEM : contains
    COLLECTOR ||--o{ PICKUP_REQUEST : handles
    RECYCLING_CENTRE ||--o{ EWASTE_ITEM : processes
    CATEGORY ||--o{ EWASTE_ITEM : classifies
```

## 📄 Deliverables
- Formatted project report (Word)
- ER diagram in crow's-foot notation

---
<p align="center">By <a href="https://www.linkedin.com/in/farhin-israili-938b07443"><b>Farhin Israili</b></a></p>
