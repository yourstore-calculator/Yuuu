# Yuuu
<!DOCTYPE html>
<html lang="en" dir="ltr">
<head>
  <meta charset="UTF-8" />
  <title>Customizable Price Calculator</title>
  <style>
    body { font-family: 'Segoe UI', sans-serif; background-color: #1e1e1e; color: white; direction: ltr; padding: 30px; }
    select, input, textarea { padding: 8px; margin: 5px 0; width: 100%; border: none; border-radius: 4px; box-sizing: border-box; background-color: #333; color: white; }
    textarea { resize: vertical; min-height: 80px; }
    .section { background-color: #252526; padding: 15px; border-radius: 8px; margin-bottom: 20px; border: 1px solid #333; }
    label { font-weight: bold; color: #00e676; }
    button { background-color: #007acc; color: white; padding: 12px 22px; border: none; margin-top: 10px; border-radius: 5px; cursor: pointer; font-size: 16px; transition: background-color 0.3s; }
    button:hover { background-color: #005a9e; }
    .btn-secondary { background-color: #555; }
    .btn-secondary:hover { background-color: #777; }
    .btn-danger { background-color: #c0392b; }
    .btn-danger:hover { background-color: #a52f22; }
    .btn-primary { background-color: #007acc; }
    .btn-primary:hover { background-color: #005a9e; }
    .results { background: #2b2b2b; padding: 20px; margin-top: 20px; border-radius: 8px; }
    .result-item { border-bottom: 1px solid #555; padding: 15px 0; line-height: 1.8; }
    .result-item:last-child { border-bottom: none; }
    .summary { font-weight: bold; color: #00e676; padding-top: 15px; border-top: 2px solid #00e676; margin-top: 15px; }
    
    /* Settings Modal Styles */
    dialog { background-color: #252526; color: white; border: 1px solid #555; border-radius: 8px; width: 80%; max-width: 900px; padding: 0; }
    dialog::backdrop { background: rgba(0, 0, 0, 0.7); }
    .modal-header { padding: 15px; border-bottom: 1px solid #555; display: flex; justify-content: space-between; align-items: center; }
    .modal-header h2 { margin: 0; }
    .modal-body { padding: 20px; max-height: 60vh; overflow-y: auto; }
    .modal-footer { padding: 15px; border-top: 1px solid #555; text-align: right; }
    .settings-category { background-color: #333; padding: 15px; border-radius: 6px; margin-bottom: 15px; }
    .settings-product { display: grid; grid-template-columns: repeat(auto-fit, minmax(120px, 1fr)); gap: 10px; align-items: center; padding: 10px; border-bottom: 1px solid #444; }
    .settings-product:last-child { border-bottom: none; }
    .product-name { font-weight: bold; font-size: 1.1em; color: #00e676; grid-column: 1 / -1; }
  </style>
</head>
<body>

<div style="display: flex; justify-content: space-between; align-items: center; margin-bottom: 20px;">
    <h1 style="margin: 0;">Price Calculator</h1>
    <button onclick="openSettings()" class="btn-secondary">Settings ⚙️</button>
</div>

<div class="section">
    <label for="customerName">Customer Name:</label>
    <input type="text" id="customerName" placeholder="e.g., John Doe" />
    <label for="customerPhone">Customer Phone:</label>
    <input type="text" id="customerPhone" placeholder="e.g., 99455082" />
</div>

<div class="section">
  <label for="mainCategory">Main Category:</label>
  <select id="mainCategory" onchange="loadSubTypes()"></select>
</div>

<div class="section">
  <label for="subType">Sub Type:</label>
  <select id="subType"></select>
</div>

<div class="section">
  <label for="height">Height (meter):</label>
  <input type="number" id="height" step="0.01" value="1" />
  <label for="width">Width (meter):</label>
  <input type="number" id="width" step="0.01" value="1" />
  <label for="quantity">Quantity:</label>
  <input type="number" id="quantity" value="1" />
</div>

<button onclick="calculate()">➕ Add to Results</button>
<button onclick="clearAllResults()" class="btn-danger">🗑️ Clear All Results</button>
<button onclick="saveAsWord()" class="btn-secondary">💾 Save as Word</button>

<div class="results" id="results"></div>

<!-- Settings Modal -->
<dialog id="settingsModal">
    <div class="modal-header">
        <h2>Calculator Settings</h2>
        <button onclick="settingsModal.close()" style="background: none; border: none; font-size: 1.5em; color: white; cursor: pointer;">&times;</button>
    </div>
    <div class="modal-body" id="settingsContent">
        <!-- Settings will be rendered here by JavaScript -->
    </div>
    <div class="modal-footer">
        <button onclick="addNewCategory()" class="btn-secondary">Add New Category</button>
        <button onclick="resetData()" class="btn-danger">Reset Data to Default</button>
        <button onclick="saveSettings()" class="btn-primary">Save and Close</button>
    </div>
</dialog>

<script>
const SHIPPING_RATE = 48;

const defaultProductData = {
    "Windows": {
        "Sample Window": { price: 30, fixed_component_cost: 10, cbm: 0.1 }
    },
    "Doors": {
        "Sample Door": { price: 50, fixed_component_cost: 20, cbm: 0.2 }
    }
};

let productData = {};
let resultsList = [];

function saveData() {
    localStorage.setItem('calculatorProductData', JSON.stringify(productData));
}

function loadData() {
    const savedData = localStorage.getItem('calculatorProductData');
    try {
        if (savedData) {
            productData = JSON.parse(savedData);
        } else {
            throw new Error("No data found, loading default.");
        }
    } catch (e) {
        productData = JSON.parse(JSON.stringify(defaultProductData));
        saveData();
    }
}

function initializeApp() {
    loadData();
    const mainCat = document.getElementById("mainCategory");
    mainCat.innerHTML = `<option value="">-- Select Category --</option>`;
    Object.keys(productData).forEach(cat => {
        if (typeof productData[cat] === 'object' && productData[cat] !== null) {
            mainCat.innerHTML += `<option value="${cat}">${cat}</option>`;
        }
    });
    loadSubTypes();
}

function loadSubTypes() {
    const mainCatVal = document.getElementById("mainCategory").value;
    const subType = document.getElementById("subType");
    subType.innerHTML = "";
    if (mainCatVal && productData[mainCatVal]) {
        Object.keys(productData[mainCatVal]).forEach(sub => {
            subType.innerHTML += `<option value="${sub}">${sub}</option>`;
        });
    }
}

function calculate() {
    const mainCatVal = document.getElementById("mainCategory").value;
    const subVal = document.getElementById("subType").value;
    if (!mainCatVal || !subVal) { alert("Please select a category and sub-type."); return; }

    const data = productData[mainCatVal][subVal];
    const newItem = {
        id: Date.now(),
        name: subVal,
        qty: parseInt(document.getElementById("quantity").value) || 1,
        h: parseFloat(document.getElementById("height").value) || 1,
        w: parseFloat(document.getElementById("width").value) || 1
    };
    resultsList.push(newItem);
    renderResults();
}

function renderResults() {
    const container = document.getElementById("results");
    container.innerHTML = "";
    let subtotal = 0;

    resultsList.forEach(item => {
        const data = findProductData(item.name);
        const area = item.h * item.w;
        const shippingCost = area * (data?.cbm || 0) * SHIPPING_RATE;
        const unitPrice = (area * (data?.price || 0)) + (data?.fixed_component_cost || 0) + shippingCost;
        const totalPrice = unitPrice * item.qty;
        subtotal += totalPrice;
        
        container.innerHTML += `
            <div class="result-item" id="item-${item.id}">
                <b>${item.name}</b> (Quantity: ${item.qty}, Dimensions: ${item.h}m x ${item.w}m)<br>
                <b>Unit Price: ${unitPrice.toFixed(2)} OMR</b> | <b>Total: ${totalPrice.toFixed(2)} OMR</b>
                <button class="btn-danger" style="float: right; padding: 5px 10px; margin: 0;" onclick="deleteItem(${item.id})">Delete</button>
            </div>`;
    });

    if (resultsList.length > 0) {
        const commission = subtotal * 0.04;
        const total = subtotal + commission;
        container.innerHTML += `
            <div class="summary">
                <div style="display: flex; justify-content: space-between;"><span>Subtotal:</span><span>${subtotal.toFixed(2)} OMR</span></div>
                <div style="display: flex; justify-content: space-between;"><span>Office Commission (4%):</span><span>${commission.toFixed(2)} OMR</span></div>
                <div style="background-color: #00e676; color: #1e1e1e; padding: 15px; border-radius: 5px; text-align: center; margin-top: 10px;">
                    <span style="font-size: 1.3em;">💰 Grand Total</span>
                    <div style="font-size: 2.0em; font-weight: bold;">${total.toFixed(2)} OMR</div>
                </div>
            </div>`;
    }
}

function deleteItem(id) {
    resultsList = resultsList.filter(item => item.id !== id);
    renderResults();
}

function clearAllResults() {
    resultsList = [];
    renderResults();
    document.getElementById("customerName").value = "";
    document.getElementById("customerPhone").value = "";
}

function openSettings() {
    const password = prompt("Enter password to access settings:");
    if (password === "0000") {
        renderSettings();
        document.getElementById('settingsModal').showModal();
    } else if (password) {
        alert("Incorrect password.");
    }
}

function renderSettings() {
    const container = document.getElementById('settingsContent');
    container.innerHTML = '';
    for (const category in productData) {
        let categoryHtml = `
            <div class="settings-category" id="settings-cat-${category.replace(/\s+/g, '')}">
                <div style="display: flex; justify-content: space-between; align-items: center; margin-bottom: 10px;">
                    <h3>${category}</h3>
                    <div>
                        <button onclick="addNewProduct('${category}')" class="btn-secondary" style="margin: 0 5px;">+ Add Product</button>
                        <button onclick="deleteCategory('${category}')" class="btn-danger" style="margin: 0;">Delete Category</button>
                    </div>
                </div>`;
        
        for (const product in productData[category]) {
            const pData = productData[category][product];
            categoryHtml += `
                <div class="settings-product" data-category="${category}" data-product="${product}">
                    <div class="product-name">${product}</div>
                    <div><label>Price/m²</label><input type="number" step="0.01" value="${pData.price || 0}" data-field="price"></div>
                    <div><label>Fixed Cost</label><input type="number" step="0.01" value="${pData.fixed_component_cost || 0}" data-field="fixed_component_cost"></div>
                    <div><label>CBM/m²</label><input type="number" step="0.01" value="${pData.cbm || 0}" data-field="cbm"></div>
                    <button onclick="deleteProduct('${category}', '${product}')" class="btn-danger" style="padding: 5px 10px; margin-top: 20px;">Delete</button>
                </div>`;
        }
        categoryHtml += `</div>`;
        container.innerHTML += categoryHtml;
    }
}

function saveSettings() {
    const newProductData = {};
    document.querySelectorAll('.settings-category').forEach(catElement => {
        const categoryName = catElement.querySelector('h3').innerText;
        newProductData[categoryName] = {};
        catElement.querySelectorAll('.settings-product').forEach(pElement => {
            const productName = pElement.querySelector('.product-name').innerText;
            newProductData[categoryName][productName] = {};
            pElement.querySelectorAll('input[data-field]').forEach(input => {
                newProductData[categoryName][productName][input.dataset.field] = parseFloat(input.value) || 0;
            });
        });
    });
    productData = newProductData;
    saveData();
    document.getElementById('settingsModal').close();
    initializeApp();
}

function resetData() {
    if (confirm("Are you sure you want to reset all data to default?")) {
        localStorage.removeItem('calculatorProductData');
        loadData();
        renderSettings();
    }
}

function addNewCategory() {
    const newCategoryName = prompt("Enter new category name:");
    if (newCategoryName && !productData[newCategoryName]) {
        productData[newCategoryName] = {};
        renderSettings();
    } else if (newCategoryName) {
        alert("This category already exists.");
    }
}

function deleteCategory(category) {
    if (confirm(`Are you sure you want to delete the entire category "${category}"?`)) {
        delete productData[category];
        renderSettings();
    }
}

function addNewProduct(category) {
    const newProductName = prompt(`Enter new product name for category "${category}":`);
    if (newProductName && !productData[category][newProductName]) {
        productData[category][newProductName] = { price: 0, fixed_component_cost: 0, cbm: 0 };
        renderSettings();
    } else if (newProductName) {
        alert("This product already exists in this category.");
    }
}

function deleteProduct(category, product) {
     if (confirm(`Are you sure you want to delete the product "${product}"?`)) {
        delete productData[category][product];
        renderSettings();
    }
}

function formatNumber(num) {
    return parseFloat(num.toFixed(2));
}

function findProductData(subTypeName) {
    for (const category in productData) {
        if (productData[category][subTypeName]) {
            return productData[category][subTypeName];
        }
    }
    return null;
}

function saveAsWord(){
    if (resultsList.length === 0) {
        alert("There are no results to save.");
        return;
    }

    const customerName = document.getElementById('customerName').value || 'Customer';
    const customerPhone = document.getElementById('customerPhone').value || 'N/A';
    
    const headerHtml = `
        <div style="width: 100%; font-family: Arial, sans-serif; text-align: center; margin-bottom: 30px; border-bottom: 2px solid #4472C4; padding-bottom: 20px;">
            <div style="font-size: 26px; font-weight: bold; color: #4472C4; margin-bottom: 15px;">
                BLUE WAVES SERVICES LLC
            </div>
            <table width="100%" style="font-family: Arial, sans-serif; font-size: 15px; color: #4472C4; border-collapse: collapse;">
                <tr>
                    <td style="text-align: left; width: 33%;">OMAN – MUSCAT</td>
                    <td style="text-align: center; width: 34%;">SR. NO. : 1595256</td>
                    <td style="text-align: right; width: 33%;">TEL: 77 22 45 11 – 90 99 88 10</td>
                </tr>
            </table>
        </div>`;

    const customerHtml = `
        <div style="background-color: #f2f2f2; border: 1px solid #ddd; color: #333; padding: 14px; font-family: Arial, sans-serif; font-size: 17px; margin-bottom: 25px; border-radius: 5px;">
            <b>Quotation for: </b> ${customerName} - ${customerPhone}
        </div>`;

    let tableHtml = `<table border="1" width="100%" style="border-collapse: collapse; font-family: Arial, sans-serif; text-align: center; font-size: 14px;">
                        <thead>
                            <tr style="background-color: #4472C4; color: white;">
                                <th style="padding: 10px;">#</th>
                                <th style="padding: 10px;">Type / Style</th>
                                <th style="padding: 10px;">Height</th>
                                <th style="padding: 10px;">Width</th>
                                <th style="padding: 10px;">Qty</th>
                                <th style="padding: 10px;">Unit Price</th>
                                <th style="padding: 10px;">Total</th>
                            </tr>
                        </thead>
                        <tbody>`;
    
    let subtotal = 0;

    resultsList.forEach((r, index) => {
        const data = findProductData(r.name);
        const area = r.h * r.w;
        const shippingCost = area * (data?.cbm || 0) * SHIPPING_RATE;
        const unitPrice = (area * (data?.price || 0)) + (data?.fixed_component_cost || 0) + shippingCost;
        const totalPrice = unitPrice * r.qty;
        subtotal += totalPrice;
        
        tableHtml += `<tr>
                        <td style="padding: 10px; font-weight: bold;">${index + 1}</td>
                        <td style="padding: 10px; font-weight: bold;">${r.name}</td>
                        <td style="padding: 10px;">${formatNumber(r.h)}m</td>
                        <td style="padding: 10px;">${formatNumber(r.w)}m</td>
                        <td style="padding: 10px;">${r.qty}</td>
                        <td style="padding: 10px; background-color: #f2f2f2;">${formatNumber(unitPrice)}</td>
                        <td style="padding: 10px; background-color: #f2f2f2; font-weight: bold;">${formatNumber(totalPrice)}</td>
                      </tr>`;
    });
    tableHtml += `</tbody></table>`;
    
    const commission = subtotal * 0.04;
    const grandTotal = subtotal + commission;

    const summaryTable = `
        <table width="45%" align="right" style="border-collapse: collapse; font-family: Arial, sans-serif; margin-top: 25px; font-size: 15px;">
            <tbody>
                <tr>
                    <td style="padding: 14px; font-weight: bold; border: 1px solid #ccc; font-size: 1.2em;">Subtotal</td>
                    <td style="padding: 14px; text-align: right; font-weight: bold; border: 1px solid #ccc; font-size: 1.2em;">${formatNumber(subtotal)} OMR</td>
                </tr>
                <tr>
                    <td style="padding: 14px; font-weight: bold; border: 1px solid #ccc; font-size: 1.2em;">Office Commission (4%)</td>
                    <td style="padding: 14px; text-align: right; font-weight: bold; background-color: #f2f2f2; border: 1px solid #ccc; font-size: 1.2em;">${formatNumber(commission)} OMR</td>
                </tr>
                <tr style="background-color: #4472C4; color: white;">
                    <td style="padding: 16px; font-weight: bold; border: 1px solid #4472C4; font-size: 1.5em;">Grand Total</td>
                    <td style="padding: 16px; text-align: right; font-weight: bold; border: 1px solid #4472C4; font-size: 1.9em; vertical-align: middle;">${formatNumber(grandTotal)} OMR</td>
                </tr>
            </tbody>
        </table>`;
    
    const footerNotesHtml = `
        <div style="clear: both; font-family: Arial, sans-serif; margin-top: 50px; text-align: center; border-top: 2px solid #4472C4; padding-top: 15px; font-size: 16px; color: #333;">
            <p style="margin: 5px 0;"><b>*Price includes delivery*</b></p>
            <p style="margin: 5px 0;"><b>*Price does not include installation*</b></p>
        </div>`;

    const finalHtml = `<html xmlns:o='urn:schemas-microsoft-com:office:office' xmlns:w='urn:schemas-microsoft-com:office:word' xmlns='http://www.w3.org/TR/REC-html40'>
                        <head><meta charset='utf-8'><title>Quotation for - ${customerName}</title></head>
                        <body dir="ltr" style="padding: 20px;">` 
                      + headerHtml + customerHtml + tableHtml + summaryTable + footerNotesHtml
                      + `</body></html>`;

    const source = 'data:application/vnd.ms-word;charset=utf-8,' + encodeURIComponent(finalHtml);
    const fileDownload = document.createElement("a");
    document.body.appendChild(fileDownload);
    fileDownload.href = source;
    fileDownload.download = `Quotation for - ${customerName}.doc`;
    fileDownload.click();
    document.body.removeChild(fileDownload);
}

initializeApp();
</script>

</body>
</html>
