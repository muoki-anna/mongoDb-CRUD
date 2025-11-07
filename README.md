# MongoDB CRUD Operations - Contact Database Checkpoint

A comprehensive MongoDB checkpoint project demonstrating all CRUD (Create, Read, Update, Delete) operations on a contact management system.

## 📋 Table of Contents
- [Project Overview](#project-overview)
- [Database Structure](#database-structure)
- [Prerequisites](#prerequisites)
- [Installation & Setup](#installation--setup)
- [Operations Performed](#operations-performed)
- [Step-by-Step Execution](#step-by-step-execution)
- [Results](#results)
- [Screenshots](#screenshots)
- [Common Issues & Solutions](#common-issues--solutions)
- [Author](#author)

---

## 📌 Project Overview

This project demonstrates fundamental MongoDB operations including:
- Creating databases and collections
- Inserting multiple documents
- Querying data with filters and conditions
- Updating existing documents
- Deleting documents based on criteria

**Database Name:** `contact`  
**Collection Name:** `contactlist`

---

## 🗄️ Database Structure

### Document Schema
```javascript
{
  _id: ObjectId,           // Auto-generated unique identifier
  lastName: String,        // Required
  firstName: String,       // Required
  email: String,          // Optional
  age: Number             // Required
}
```

### Sample Document
```javascript
{
  _id: ObjectId("690db8ee14f80ba2cbcebea8"),
  lastName: "Ben",
  firstName: "Moris",
  email: "ben@gmail.com",
  age: 26
}
```

---

## ✅ Prerequisites

Before starting, ensure you have:

- **MongoDB** (version 6.0 or higher)
  - Download from: [mongodb.com/download-center/community](https://www.mongodb.com/try/download/community)
- **MongoDB Shell (mongosh)** - Usually included with MongoDB
- **MongoDB Compass** (optional, for GUI) - Recommended for beginners
- **Git** - For version control and GitHub upload
- **Text Editor** - VS Code, Sublime, or any code editor

---

## 🚀 Installation & Setup

### Step 1: Install MongoDB

#### Windows:
1. Download MongoDB Community Server
2. Run the installer (choose "Complete" installation)
3. MongoDB Compass will be installed automatically

#### macOS:
```bash
brew tap mongodb/brew
brew install mongodb-community
brew services start mongodb-community
```

#### Linux (Ubuntu):
```bash
sudo apt-get install -y mongodb-org
sudo systemctl start mongod
sudo systemctl enable mongod
```

### Step 2: Verify Installation

```bash
# Check MongoDB is running
mongosh

# You should see:
# Current Mongosh Log ID: xxxxx
# Connecting to: mongodb://127.0.0.1:27017
```

### Step 3: Clone This Repository

```bash
git clone https://github.com/YOUR_USERNAME/mongodb-crud-contact.git
cd mongodb-crud-contact
```

---

## 📝 Operations Performed

### 1. **CREATE Operations**

#### Create Database and Collection
```javascript
use contact
db.createCollection("contactlist")
```

#### Insert Documents
```javascript
db.contactlist.insertMany([
  {
    lastName: "Ben",
    firstName: "Moris",
    email: "ben@gmail.com",
    age: 26
  },
  {
    lastName: "Kefi",
    firstName: "Seif",
    email: "kefi@gmail.com",
    age: 15
  },
  {
    lastName: "Emilie",
    firstName: "brouge",
    email: "emilie.b@gmail.com",
    age: 40
  },
  {
    lastName: "Alex",
    firstName: "brown",
    age: 4
  },
  {
    lastName: "Denzel",
    firstName: "Washington",
    age: 3
  }
])
```

### 2. **READ Operations**

#### Display All Contacts
```javascript
db.contactlist.find()
```

#### Display One Contact by ID
```javascript
// First get all IDs
db.contactlist.find()

// Then find one by ID (replace with actual ID)
db.contactlist.findOne({_id: ObjectId("690db8ee14f80ba2cbcebea8")})
```

#### Display Contacts with Age > 18
```javascript
db.contactlist.find({age: {$gt: 18}})
```
**Expected Result:** Ben Moris (26) and Emilie brouge (40)

#### Display Contacts with Age > 18 AND Name Containing "ah"
```javascript
db.contactlist.find({
  age: {$gt: 18},
  lastName: {$regex: "ah", $options: "i"}
})
```
**Expected Result:** No documents (none contain "ah")

### 3. **UPDATE Operations**

#### Change "Kefi Seif" to "Kefi Anis"
```javascript
db.contactlist.updateOne(
  {lastName: "Kefi", firstName: "Seif"},
  {$set: {firstName: "Anis"}}
)

// Verify the update
db.contactlist.find({lastName: "Kefi"})
```

### 4. **DELETE Operations**

#### Delete Contacts Aged Under 5
```javascript
db.contactlist.deleteMany({age: {$lt: 5}})
```
**Deleted:** Alex (4) and Denzel (3)

#### Display Final Results
```javascript
db.contactlist.find()
```

---

## 🔄 Step-by-Step Execution

### Quick Start Guide

1. **Open MongoDB Shell:**
   ```bash
   mongosh
   ```

2. **Run all commands from `mongodb-queries.js`:**
   ```bash
   # Either copy-paste commands one by one
   # Or load the file (if in same directory):
   load('mongodb-queries.js')
   ```

3. **Take screenshots after each major operation**

4. **Verify your results:**
   ```javascript
   // Check final count
   db.contactlist.countDocuments()
   // Should return: 3
   
   // List all final contacts
   db.contactlist.find().pretty()
   ```

---

## 📊 Results

### Initial Data (5 Documents)
| # | Name | Age | Email |
|---|------|-----|-------|
| 1 | Ben Moris | 26 | ben@gmail.com |
| 2 | Kefi Seif | 15 | kefi@gmail.com |
| 3 | Emilie brouge | 40 | emilie.b@gmail.com |
| 4 | Alex brown | 4 | N/A |
| 5 | Denzel Washington | 3 | N/A |

### Operations Summary
- ✅ **Inserted:** 5 documents
- ✅ **Updated:** 1 document (Kefi Seif → Kefi Anis)
- ✅ **Deleted:** 2 documents (age < 5)
- ✅ **Remaining:** 3 documents

### Final Data (3 Documents)
| # | Name | Age | Email |
|---|------|-----|-------|
| 1 | Ben Moris | 26 | ben@gmail.com |
| 2 | Kefi Anis | 15 | kefi@gmail.com |
| 3 | Emilie brouge | 40 | emilie.b@gmail.com |

---

## 📸 Screenshots

All execution screenshots are located in the `/screenshots` folder:

1. **`01-insert-documents.png`** - Initial data insertion result
2. **`02-find-all.png`** - All 5 contacts displayed
3. **`03-find-by-id.png`** - Single contact found by ObjectId
4. **`04-find-age-gt-18.png`** - Contacts with age > 18 (2 results)
5. **`05-find-age-and-name.png`** - Age > 18 AND name with "ah" (0 results)
6. **`06-update-kefi.png`** - Update operation result
7. **`07-delete-under-5.png`** - Delete operation (2 deleted)
8. **`08-final-find-all.png`** - Final 3 contacts remaining

### How to Take Screenshots

**Windows:** `Windows + Shift + S`  
**Mac:** `Command + Shift + 4`  
**Linux:** `PrtSc` or Screenshot tool

---

## 🛠️ MongoDB Query Operators Used

| Operator | Description | Example |
|----------|-------------|---------|
| `$gt` | Greater than | `{age: {$gt: 18}}` |
| `$lt` | Less than | `{age: {$lt: 5}}` |
| `$regex` | Pattern matching | `{name: {$regex: "ah"}}` |
| `$set` | Update fields | `{$set: {firstName: "Anis"}}` |

---

## ❗ Common Issues & Solutions

### Issue 1: MongoDB Won't Start
```bash
# Check if MongoDB is running
sudo systemctl status mongod

# Start MongoDB
sudo systemctl start mongod
```

### Issue 2: "objectId is not defined"
**Problem:** Wrong capitalization  
**Solution:** Use `ObjectId()` with capital O and I
```javascript
// ❌ Wrong
db.contactlist.findOne({_id: objectId("...")})

// ✅ Correct
db.contactlist.findOne({_id: ObjectId("...")})
```

### Issue 3: Syntax Error - Missing Commas
```javascript
// ❌ Wrong
{lastName:"Ben" firstName:"Moris" age:26}

// ✅ Correct
{lastName:"Ben", firstName:"Moris", age:26}
```

### Issue 4: Database Not Showing in `show dbs`
**Solution:** Database only appears after you insert data
```javascript
use contact
show dbs  // Won't show 'contact' yet

db.contactlist.insertOne({test: "data"})
show dbs  // NOW 'contact' appears!
```

---

## 📚 Additional Resources

- [MongoDB Official Documentation](https://docs.mongodb.com/)
- [MongoDB CRUD Operations Guide](https://docs.mongodb.com/manual/crud/)
- [MongoDB Query Operators](https://docs.mongodb.com/manual/reference/operator/query/)
- [MongoDB University](https://university.mongodb.com/) - Free courses
- [MongoDB Compass Documentation](https://docs.mongodb.com/compass/)

---

## 🗂️ Project Structure

```
mongodb-crud-contact/
│
├── README.md                      # This file
├── mongodb-queries.js             # All MongoDB commands
├── .gitignore                     # Git ignore file
│
└── screenshots/                   # All execution screenshots
    ├── 01-insert-documents.png
    ├── 02-find-all.png
    ├── 03-find-by-id.png
    ├── 04-find-age-gt-18.png
    ├── 05-find-age-and-name.png
    ├── 06-update-kefi.png
    ├── 07-delete-under-5.png
    └── 08-final-find-all.png
```

---

## 🚀 Pushing to GitHub

```bash
# Initialize repository
git init

# Add all files
git add .

# Commit changes
git commit -m "MongoDB CRUD operations checkpoint completed"

# Add remote repository
git remote add origin https://github.com/YOUR_USERNAME/mongodb-crud-contact.git

# Push to GitHub
git branch -M main
git push -u origin main
```

---

## 🎯 Learning Outcomes

By completing this checkpoint, you will understand:

✅ How to create MongoDB databases and collections  
✅ CRUD operations (Create, Read, Update, Delete)  
✅ MongoDB query operators (`$gt`, `$lt`, `$regex`)  
✅ Document structure and ObjectId  
✅ Filtering and querying data  
✅ Updating specific documents  
✅ Deleting documents with conditions  
✅ Version control with Git and GitHub  

---

## 👤 Author

**Your Name**  
- GitHub: [@yourusername](https://github.com/yourusername)
- Email: your.email@example.com

---

## 📅 Date

Created: November 7, 2025

---

## 📄 License

This project is for educational purposes as part of a MongoDB checkpoint assignment.

---

## 🙏 Acknowledgments

- MongoDB Documentation Team
- Course Instructors
- Anthropic's Claude AI for assistance

---

## ⭐ Show Your Support

If this helped you understand MongoDB CRUD operations, give it a ⭐ on GitHub!

---

**Happy Coding! 🚀**
