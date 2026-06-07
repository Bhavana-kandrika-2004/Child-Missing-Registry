# 🔍 Missing Child Registry

A secure, QR-based web application to register missing children, generate wristband QR codes, and file complaint reports — built with **Streamlit**.

---

## ✨ Features

| Feature | Description |
|---|---|
| 📝 **Child Registration** | Register child details (name, age, gender, parent, contacts, address, photo) |
| 🏷️ **QR Wristband** | Auto-generates a unique QR code and printable wristband/pendant on registration |
| 🔎 **Complaint Filing** | Scan or enter the QR ID to view child details and file a located/found report |
| 💾 **JSON Storage** | All data stored in local JSON files — easy to inspect and back up |

---

## 📁 Project Structure

```
missing-child-registry/
├── app.py                  # Main application
├── requirements.txt        # Python dependencies
├── packages.txt            # System packages (for Streamlit Cloud)
├── .streamlit/
│   └── config.toml         # Theme & server config
├── data/
│   ├── registrations.json  # Child registration records (auto-created)
│   ├── complaints.json     # Complaint reports (auto-created)
│   └── images/             # Uploaded child photos (auto-created)
└── README.md
```

---

## 📋 How It Works

### Register a Child
1. Click **Register** on the home page
2. Fill in the child's details and upload a photo
3. Click **Register & Generate QR Code**
4. Download the **QR Code** or the **Wristband/Pendant** card
5. Print, laminate, and attach to the child

### File a Complaint
1. Click **Complaint Registration** on the home page
2. Upload a photo of the QR code **or** enter the Unique ID manually
3. Child details will appear on screen
4. Fill in your contact info, location, and notes
5. Click **Submit Complaint Report**


---

*Built with ❤️ to help bring children home safely.*
