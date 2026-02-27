# Vivis_Cloud
Stationery management system with inventory control, sales recording, and real-time reports. Features Excel import/export, critical stock alerts, inline product editing, and statistics dashboard. Built with React and XLSX for small businesses.
# ☁️ Vivis Cloud - Stationery Management System

Complete web system for inventory and sales management for stationery stores and small businesses. Built with AI, React and modern design using Tailwind CSS.

## 🚀 Features

### 📦 Inventory Management
- Complete product control with inline editing
- Total inventory value visualization
- Stock status with visual indicators (Critical, Low, Normal)
- Automatic alerts for products with stock ≤ 10 units

### 🛒 Sales System
- Quick sales registration with automatic validation
- Real-time inventory updates
- Detailed summary before confirming each sale
- Complete transaction history

### 📊 Reports and Analytics
- Dashboard with real-time statistics:
  - Total earnings
  - Total products in inventory
  - Number of sales completed
  - Critical stock alerts
- Sales report export to Excel
- Final inventory export to Excel

### 📥 Data Import
- Bulk product import from Excel files
- Simple format: Name, Quantity, Price
- Automatic data validation

## 🛠️ Technologies

- **React** - User interface framework
- **Tailwind CSS** - Responsive styles and design
- **XLSX (SheetJS)** - Excel file import and export
- **JavaScript ES6+** - Business logic

## 📋 Requirements

- Node.js 14 or higher
- npm or yarn

## ⚙️ Installation

1. Clone the repository:
```bash
git clone https://github.com/your-username/vivis-cloud.git
cd vivis-cloud
```

2. Install dependencies:
```bash
npm install
```

3. Start the development server:
```bash
npm start
```

4. Open your browser at `http://localhost:3000`

## 📦 Main Dependencies
```json
{
  "react": "^18.x",
  "xlsx": "^0.18.x"
}
```

## 📖 Usage

### Import Products from Excel

1. Prepare an Excel file with the following format:

| Product Name | Quantity | Price |
|--------------|----------|-------|
| Notebook     | 50       | 2500  |
| Pen          | 100      | 800   |

2. Go to the **"Import Excel"** section
3. Click **"Browse Files"**
4. Select your Excel file
5. Products will be loaded automatically

### Register a Sale

1. Go to the **"Sell"** section
2. Select the product from the dropdown menu
3. Enter the quantity to sell
4. Review the sale summary
5. Click **"Confirm and Register Sale"**
6. The inventory will update automatically

### Edit Products

1. Go to the **"Inventory"** section
2. Click the **"✏️ Edit"** button on the product you want to modify
3. Update the quantity and/or price
4. Click **"✅ Save"**

### Export Reports

1. Go to the **"Reports"** section
2. Click on:
   - **"📤 Export Sales"** to download the sales report
   - **"📦 Export Inventory"** to download the current inventory
3. Files will be downloaded with today's date

## 🎨 Design Features

- Intuitive and modern interface
- Responsive design for mobile and tablets
- Color coding to identify statuses:
  - 🟢 Green: Normal stock (>20 units)
  - 🟡 Yellow: Low stock (11-20 units)
  - 🔴 Red: Critical stock (≤10 units)
- Visual notifications for each action
- Dashboard with real-time metrics

## 🔒 Security Notes

- Data is stored in memory during the session
- localStorage is not used due to environment restrictions
- Data is lost when the page is reloaded
- Recommended: Export reports regularly


## 🤝 Contributing

Contributions are welcome. Please:

1. Fork the project
2. Create a branch for your feature (`git checkout -b feature/NewFeature`)
3. Commit your changes (`git commit -m 'Add new feature'`)
4. Push to the branch (`git push origin feature/NewFeature`)
5. Open a Pull Request

## 📄 License

This project is under the MIT License. See the `LICENSE` file for more details.

## 👤 Author

Your Name - [@NicolasVaronBernal]([https://github.com/your-username](https://github.com/NicolasVaronBernal))

## 📞 Support

If you have any questions or suggestions, open an issue in the repository.

---

⭐ If this project was useful to you, consider giving it a star on GitHub!
```
