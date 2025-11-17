<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Coca-Cola Beverage Order Selection</title>
    <style>
        * {
            box-sizing: border-box;
            margin: 0;
            padding: 0;
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
        }
        
        body {
            background: linear-gradient(135deg, #8b0000 0%, #9e1b1b 50%, #8b0000 100%);
            color: #fff;
            line-height: 1.6;
            padding: 20px;
            min-height: 100vh;
        }
        
        .container {
            max-width: 1200px;
            margin: 0 auto;
            background-color: rgba(255, 255, 255, 0.95);
            border-radius: 12px;
            box-shadow: 0 10px 30px rgba(0, 0, 0, 0.4);
            padding: 25px;
            color: #333;
        }
        
        header {
            text-align: center;
            margin-bottom: 30px;
            padding-bottom: 20px;
            border-bottom: 2px solid #8b0000;
        }
        
        h1 {
            color: #8b0000;
            margin-bottom: 10px;
            font-size: 32px;
            font-weight: 700;
            text-transform: uppercase;
            letter-spacing: 1px;
            text-shadow: 1px 1px 3px rgba(0, 0, 0, 0.2);
        }
        
        .instructions {
            color: #444;
            font-size: 16px;
            margin-bottom: 20px;
        }
        
        .date-container {
            display: flex;
            justify-content: center;
            align-items: center;
            gap: 15px;
            margin-bottom: 20px;
            background-color: #f8f8f8;
            padding: 15px;
            border-radius: 8px;
            box-shadow: 0 2px 5px rgba(0, 0, 0, 0.1);
        }
        
        .date-label {
            font-weight: 600;
            color: #8b0000;
        }
        
        .date-input {
            padding: 10px 15px;
            border: 2px solid #ccc;
            border-radius: 6px;
            font-size: 16px;
            background-color: white;
        }
        
        .search-container {
            margin-bottom: 25px;
            position: relative;
        }
        
        .search-input {
            width: 100%;
            padding: 12px 20px;
            border: 2px solid #ccc;
            border-radius: 8px;
            font-size: 16px;
            transition: border-color 0.3s;
            background-color: white;
        }
        
        .search-input:focus {
            outline: none;
            border-color: #8b0000;
            box-shadow: 0 0 0 2px rgba(139, 0, 0, 0.2);
        }
        
        .search-icon {
            position: absolute;
            right: 15px;
            top: 50%;
            transform: translateY(-50%);
            color: #8b0000;
        }
        
        .products-grid {
            display: grid;
            grid-template-columns: repeat(auto-fill, minmax(300px, 1fr));
            gap: 18px;
            margin-bottom: 30px;
        }
        
        .product-card {
            background-color: #fff;
            border: 2px solid #ddd;
            border-radius: 10px;
            padding: 18px;
            cursor: pointer;
            transition: all 0.3s ease;
            position: relative;
            box-shadow: 0 3px 10px rgba(0, 0, 0, 0.1);
        }
        
        .product-card:hover {
            transform: translateY(-5px);
            box-shadow: 0 8px 20px rgba(0, 0, 0, 0.15);
            border-color: #8b0000;
        }
        
        .product-card.selected {
            background-color: #f8e8e8;
            border-color: #8b0000;
            box-shadow: 0 5px 15px rgba(139, 0, 0, 0.2);
        }
        
        .product-name {
            font-weight: 600;
            font-size: 16px;
            margin-bottom: 8px;
            color: #8b0000;
        }
        
        .product-details {
            display: flex;
            justify-content: space-between;
            font-size: 14px;
            color: #666;
        }
        
        .selection-options {
            margin-top: 15px;
            display: none;
        }
        
        .product-card.selected .selection-options {
            display: block;
        }
        
        .option-group {
            margin-bottom: 15px;
        }
        
        .option-label {
            display: block;
            margin-bottom: 8px;
            font-weight: 500;
            color: #8b0000;
        }
        
        .quantity-controls {
            display: flex;
            align-items: center;
            gap: 15px;
        }
        
        .quantity-btn {
            width: 36px;
            height: 36px;
            border-radius: 50%;
            border: none;
            background-color: #8b0000;
            color: white;
            font-weight: bold;
            font-size: 18px;
            cursor: pointer;
            display: flex;
            align-items: center;
            justify-content: center;
            transition: all 0.3s;
            box-shadow: 0 2px 5px rgba(0,0,0,0.2);
        }
        
        .quantity-btn:hover {
            background-color: #a00000;
            transform: scale(1.05);
        }
        
        .quantity-btn:active {
            transform: scale(0.95);
        }
        
        .quantity-display {
            width: 60px;
            text-align: center;
            font-weight: 600;
            font-size: 18px;
            padding: 8px;
            border: 2px solid #8b0000;
            border-radius: 6px;
            background-color: white;
        }
        
        .summary-section {
            background-color: #f8f8f8;
            border-radius: 10px;
            padding: 20px;
            margin-top: 30px;
            border: 2px solid #8b0000;
        }
        
        .summary-title {
            font-size: 20px;
            font-weight: 600;
            margin-bottom: 15px;
            color: #8b0000;
            text-align: center;
        }
        
        .summary-items {
            max-height: 300px;
            overflow-y: auto;
            margin-bottom: 15px;
        }
        
        .summary-item {
            display: flex;
            justify-content: space-between;
            padding: 12px 0;
            border-bottom: 1px solid #ddd;
        }
        
        .summary-item:last-child {
            border-bottom: none;
        }
        
        .item-name {
            font-weight: 500;
        }
        
        .item-quantity {
            font-weight: 600;
            color: #8b0000;
        }
        
        .action-buttons {
            display: flex;
            justify-content: center;
            gap: 15px;
            margin-top: 20px;
            flex-wrap: wrap;
        }
        
        .btn {
            padding: 12px 30px;
            border: none;
            border-radius: 6px;
            cursor: pointer;
            font-weight: 600;
            transition: all 0.3s;
            font-size: 16px;
            box-shadow: 0 3px 5px rgba(0,0,0,0.2);
        }
        
        .btn-primary {
            background-color: #8b0000;
            color: white;
        }
        
        .btn-primary:hover {
            background-color: #a00000;
            transform: translateY(-2px);
            box-shadow: 0 5px 10px rgba(0,0,0,0.2);
        }
        
        .btn-secondary {
            background-color: #333;
            color: white;
        }
        
        .btn-secondary:hover {
            background-color: #555;
            transform: translateY(-2px);
            box-shadow: 0 5px 10px rgba(0,0,0,0.2);
        }
        
        .btn-info {
            background-color: #0066cc;
            color: white;
        }
        
        .btn-info:hover {
            background-color: #0077dd;
            transform: translateY(-2px);
            box-shadow: 0 5px 10px rgba(0,0,0,0.2);
        }
        
        .btn-warning {
            background-color: #cc6600;
            color: white;
        }
        
        .btn-warning:hover {
            background-color: #dd7700;
            transform: translateY(-2px);
            box-shadow: 0 5px 10px rgba(0,0,0,0.2);
        }
        
        .empty-message {
            text-align: center;
            padding: 20px;
            color: #666;
            font-style: italic;
        }
        
        .notification {
            position: fixed;
            top: 20px;
            right: 20px;
            padding: 15px 20px;
            background-color: #8b0000;
            color: white;
            border-radius: 6px;
            box-shadow: 0 4px 12px rgba(0,0,0,0.3);
            z-index: 1000;
            display: none;
        }
        
        @media (max-width: 768px) {
            .products-grid {
                grid-template-columns: 1fr;
            }
            
            .action-buttons {
                flex-direction: column;
            }
            
            .btn {
                width: 100%;
            }
            
            .date-container {
                flex-direction: column;
                gap: 10px;
            }
        }
    </style>
</head>
<body>
    <div class="container">
        <header>
            <h1>Coca-Cola Beverage Order Selection</h1>
            <p class="instructions">Click on a product to select it, then adjust boxes and pieces quantities using + and - buttons.</p>
        </header>
        
        <div class="date-container">
            <span class="date-label">Order Date:</span>
            <input type="date" class="date-input" id="orderDate" value="">
        </div>
        
        <div class="search-container">
            <input type="text" class="search-input" id="searchInput" placeholder="Search for products...">
            <div class="search-icon">🔍</div>
        </div>
        
        <div class="products-grid" id="productsContainer">
            <!-- Products will be dynamically inserted here -->
        </div>
        
        <div class="summary-section">
            <h2 class="summary-title">Order Summary</h2>
            <div class="summary-items" id="orderSummary">
                <div class="empty-message">No items selected yet. Click on products above to add them to your order.</div>
            </div>
            
            <div class="action-buttons">
                <button class="btn btn-secondary" id="clearBtn">Clear All</button>
                <button class="btn btn-info" id="saveBtn">Save Order</button>
                <button class="btn btn-warning" id="loadBtn">Load Previous</button>
                <button class="btn btn-primary" id="exportBtn">Export to Excel</button>
            </div>
        </div>
    </div>

    <div class="notification" id="notification">
        Order saved successfully!
    </div>

    <script>
        // Product data from the image
        const products = [
            { id: 1, name: "DIET CAN 300 ML", boxCity: 24 },
            { id: 2, name: "FANTA 250 ML PET ASSP", boxCity: 28 },
            { id: 3, name: "COKE 250 ML PET ASSP", boxCity: 28 },
            { id: 4, name: "LIMCA 250 ML PET", boxCity: 28 },
            { id: 5, name: "SPRITE 250 ML PET ASSP", boxCity: 28 },
            { id: 6, name: "THUMS UP 250 ML PET ASSP", boxCity: 28 },
            { id: 7, name: "THUMP CAN 300 ML", boxCity: 24 },
            { id: 8, name: "COKE CAN 300 ML", boxCity: 24 },
            { id: 9, name: "FANTA CAN 300 ML", boxCity: 24 },
            { id: 10, name: "SPRITE CAN 300 ML", boxCity: 24 },
            { id: 11, name: "COKE ZERO CAN 300 ML", boxCity: 24 },
            { id: 12, name: "COCK 1000 ML", boxCity: 15 },
            { id: 13, name: "FANTA 1000 ML", boxCity: 15 },
            { id: 14, name: "SPRITE 1000 ML", boxCity: 15 },
            { id: 15, name: "THUMP 1000 ML", boxCity: 15 },
            { id: 16, name: "THUMP 2250 ML", boxCity: 9 },
            { id: 17, name: "COKE 2250 ML", boxCity: 9 },
            { id: 18, name: "SPRITE 2250 ML", boxCity: 9 },
            { id: 19, name: "SPRITE ZERO SUGAR 500 ML PET", boxCity: 24 },
            { id: 20, name: "THUMS UP X FORCE 500 ML PET", boxCity: 24 },
            { id: 21, name: "FANTA 740 ML", boxCity: 24 },
            { id: 22, name: "SPRITE 740 ML", boxCity: 24 },
            { id: 23, name: "THUMP 740 ML", boxCity: 24 },
            { id: 24, name: "K.SODA 750 ML", boxCity: 24 },
            { id: 25, name: "THUMP 200 ML RGB", boxCity: 24 },
            { id: 26, name: "MMPO 200 ML PET", boxCity: 30 },
            { id: 27, name: "MAAZA 600 ML", boxCity: 24 },
            { id: 28, name: "MAAZA MANGO 850 ML PET", boxCity: 15 },
            { id: 29, name: "MAAZAREFRESH TTP 125 ML", boxCity: 40 },
            { id: 30, name: "KINLEY WATER 1000 ML", boxCity: 15 },
            { id: 31, name: "KINLEY PLUS WATER 1000 ML", boxCity: 15 },
            { id: 32, name: "KINLEY WATER 500 ML", boxCity: 24 },
            { id: 33, name: "PREDATOR GOLD CAN 300 ML", boxCity: 24 },
            { id: 34, name: "MONSTER CAN 350 ML", boxCity: 24 },
            { id: 35, name: "SMART WATER 750 ML PET", boxCity: 12 },
            { id: 36, name: "SCHWEPPES GINGER ALE CAN 300 ML", boxCity: 24 }
        ];

        // Store selected products
        let selectedProducts = [];
        
        // Set today's date as default
        document.addEventListener('DOMContentLoaded', function() {
            const today = new Date().toISOString().split('T')[0];
            document.getElementById('orderDate').value = today;
            
            renderProducts();
            setupEventListeners();
            loadSavedOrders();
        });

        // Render all products
        function renderProducts(filteredProducts = products) {
            const container = document.getElementById('productsContainer');
            container.innerHTML = '';
            
            filteredProducts.forEach(product => {
                const isSelected = selectedProducts.some(p => p.id === product.id);
                const selectedProduct = selectedProducts.find(p => p.id === product.id);
                
                const productCard = document.createElement('div');
                productCard.className = `product-card ${isSelected ? 'selected' : ''}`;
                productCard.dataset.id = product.id;
                
                productCard.innerHTML = `
                    <div class="product-name">${product.name}</div>
                    <div class="product-details">
                        <span>Per Box: ${product.boxCity} pcs</span>
                    </div>
                    <div class="selection-options">
                        <div class="option-group">
                            <div class="option-label">Load Boxes:</div>
                            <div class="quantity-controls">
                                <button class="quantity-btn minus-btn" data-type="boxes">-</button>
                                <div class="quantity-display boxes-display">${selectedProduct ? selectedProduct.boxes : 0}</div>
                                <button class="quantity-btn plus-btn" data-type="boxes">+</button>
                            </div>
                        </div>
                        <div class="option-group">
                            <div class="option-label">Load Pieces:</div>
                            <div class="quantity-controls">
                                <button class="quantity-btn minus-btn" data-type="pieces">-</button>
                                <div class="quantity-display pieces-display">${selectedProduct ? selectedProduct.pieces : 0}</div>
                                <button class="quantity-btn plus-btn" data-type="pieces">+</button>
                            </div>
                        </div>
                    </div>
                `;
                
                container.appendChild(productCard);
            });
        }

        // Set up event listeners
        function setupEventListeners() {
            // Product selection
            document.getElementById('productsContainer').addEventListener('click', function(e) {
                const productCard = e.target.closest('.product-card');
                if (!productCard) return;
                
                const productId = parseInt(productCard.dataset.id);
                const product = products.find(p => p.id === productId);
                
                // If clicking on quantity controls, don't toggle selection
                if (e.target.classList.contains('quantity-btn') ||
                    e.target.classList.contains('quantity-display')) {
                    return;
                }
                
                // Toggle selection
                if (productCard.classList.contains('selected')) {
                    productCard.classList.remove('selected');
                    selectedProducts = selectedProducts.filter(p => p.id !== productId);
                } else {
                    productCard.classList.add('selected');
                    selectedProducts.push({
                        ...product,
                        boxes: 0,
                        pieces: 0
                    });
                }
                
                renderProducts(getFilteredProducts());
                updateOrderSummary();
            });
            
            // Quantity buttons
            document.getElementById('productsContainer').addEventListener('click', function(e) {
                if (e.target.classList.contains('plus-btn') || e.target.classList.contains('minus-btn')) {
                    const productCard = e.target.closest('.product-card');
                    const productId = parseInt(productCard.dataset.id);
                    const productIndex = selectedProducts.findIndex(p => p.id === productId);
                    const quantityType = e.target.dataset.type;
                    
                    if (productIndex !== -1) {
                        if (e.target.classList.contains('plus-btn')) {
                            selectedProducts[productIndex][quantityType]++;
                        } else if (e.target.classList.contains('minus-btn') && selectedProducts[productIndex][quantityType] > 0) {
                            selectedProducts[productIndex][quantityType]--;
                        }
                        
                        renderProducts(getFilteredProducts());
                        updateOrderSummary();
                    }
                }
            });
            
            // Search functionality
            document.getElementById('searchInput').addEventListener('input', function(e) {
                renderProducts(getFilteredProducts());
            });
            
            // Clear button
            document.getElementById('clearBtn').addEventListener('click', function() {
                selectedProducts = [];
                renderProducts(getFilteredProducts());
                updateOrderSummary();
            });
            
            // Save button
            document.getElementById('saveBtn').addEventListener('click', function() {
                saveOrder();
            });
            
            // Load button
            document.getElementById('loadBtn').addEventListener('click', function() {
                loadOrder();
            });
            
            // Export button
            document.getElementById('exportBtn').addEventListener('click', function() {
                exportToExcel();
            });
        }

        // Get filtered products based on search
        function getFilteredProducts() {
            const searchTerm = document.getElementById('searchInput').value.toLowerCase();
            if (!searchTerm) return products;
            
            return products.filter(product => 
                product.name.toLowerCase().includes(searchTerm)
            );
        }

        // Update the order summary
        function updateOrderSummary() {
            const summaryContainer = document.getElementById('orderSummary');
            
            if (selectedProducts.length === 0) {
                summaryContainer.innerHTML = '<div class="empty-message">No items selected yet. Click on products above to add them to your order.</div>';
                return;
            }
            
            let summaryHTML = '';
            
            selectedProducts.forEach(product => {
                if (product.boxes === 0 && product.pieces === 0) return;
                
                let quantityText = '';
                if (product.boxes > 0) {
                    quantityText += `${product.boxes} boxes`;
                }
                if (product.boxes > 0 && product.pieces > 0) {
                    quantityText += " + ";
                }
                if (product.pieces > 0) {
                    quantityText += `${product.pieces} pieces`;
                }
                
                summaryHTML += `
                    <div class="summary-item">
                        <div class="item-name">${product.name}</div>
                        <div class="item-quantity">${quantityText}</div>
                    </div>
                `;
            });
            
            if (summaryHTML === '') {
                summaryHTML = '<div class="empty-message">Products selected but no quantities entered. Please enter quantities above.</div>';
            }
            
            summaryContainer.innerHTML = summaryHTML;
        }

        // Save order to localStorage
        function saveOrder() {
            const orderDate = document.getElementById('orderDate').value;
            
            if (!orderDate) {
                alert('Please select a date for the order.');
                return;
            }
            
            if (selectedProducts.length === 0) {
                alert('Please select at least one product.');
                return;
            }
            
            // Check if at least one product has quantity
            const hasQuantity = selectedProducts.some(p => p.boxes > 0 || p.pieces > 0);
            if (!hasQuantity) {
                alert('Please enter quantity for at least one product.');
                return;
            }
            
            // Create order object
            const order = {
                date: orderDate,
                items: selectedProducts.filter(p => p.boxes > 0 || p.pieces > 0)
            };
            
            // Get existing orders from localStorage
            let orders = JSON.parse(localStorage.getItem('beverageOrders')) || [];
            
            // Check if order for this date already exists
            const existingOrderIndex = orders.findIndex(o => o.date === orderDate);
            if (existingOrderIndex !== -1) {
                // Update existing order
                orders[existingOrderIndex] = order;
            } else {
                // Add new order
                orders.push(order);
            }
            
            // Save to localStorage
            localStorage.setItem('beverageOrders', JSON.stringify(orders));
            
            // Show notification
            showNotification('Order saved successfully!');
            
            console.log('Order saved:', order);
        }

        // Load saved orders list
        function loadSavedOrders() {
            const orders = JSON.parse(localStorage.getItem('beverageOrders')) || [];
            // This function would typically populate a dropdown for selecting previous orders
        }

        // Load a specific order
        function loadOrder() {
            const orders = JSON.parse(localStorage.getItem('beverageOrders')) || [];
            
            if (orders.length === 0) {
                alert('No saved orders found.');
                return;
            }
            
            // For simplicity, we'll load the most recent order
            // In a real app, you'd provide a way to select which order to load
            const mostRecentOrder = orders[orders.length - 1];
            
            // Set the date
            document.getElementById('orderDate').value = mostRecentOrder.date;
            
            // Set the selected products
            selectedProducts = mostRecentOrder.items.map(item => {
                const product = products.find(p => p.id === item.id);
                return {
                    ...product,
                    boxes: item.boxes,
                    pieces: item.pieces
                };
            });
            
            renderProducts();
            updateOrderSummary();
            
            showNotification('Previous order loaded successfully!');
        }

        // Export to Excel
        function exportToExcel() {
            const orderDate = document.getElementById('orderDate').value;
            const fileName = `CocaCola_Order_${orderDate}.csv`;
            
            // Create CSV content
            let csvContent = "Product,Boxes,Pieces,Total Pieces\n";
            
            selectedProducts.forEach(product => {
                if (product.boxes > 0 || product.pieces > 0) {
                    const totalPieces = (product.boxes * product.boxCity) + product.pieces;
                    csvContent += `"${product.name}",${product.boxes},${product.pieces},${totalPieces}\n`;
                }
            });
            
            // Create and download the file
            const blob = new Blob([csvContent], { type: 'text/csv;charset=utf-8;' });
            const link = document.createElement("a");
            
            if (link.download !== undefined) {
                // Create a link to the file
                const url = URL.createObjectURL(blob);
                link.setAttribute("href", url);
                link.setAttribute("download", fileName);
                link.style.visibility = 'hidden';
                document.body.appendChild(link);
                link.click();
                document.body.removeChild(link);
                
                showNotification('Order exported to Excel successfully!');
            } else {
                alert('Your browser does not support file download. Please try a different browser.');
            }
        }

        // Show notification
        function showNotification(message) {
            const notification = document.getElementById('notification');
            notification.textContent = message;
            notification.style.display = 'block';
            
            setTimeout(() => {
                notification.style.display = 'none';
            }, 3000);
        }
    </script>
</body>
</html>
