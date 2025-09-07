<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Aarya's Kitchen</title>
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700&display=swap" rel="stylesheet">
    <script src="https://cdn.tailwindcss.com"></script>
    <!-- Firebase Libraries -->
    <script type="module">
        import { initializeApp } from "https://www.gstatic.com/firebasejs/11.6.1/firebase-app.js";
        import { getAuth, signInAnonymously, signInWithCustomToken, onAuthStateChanged } from "https://www.gstatic.com/firebasejs/11.6.1/firebase-auth.js";
        import { getFirestore, doc, setDoc, onSnapshot, collection, addDoc, getDocs, query, orderBy, serverTimestamp } from "https://www.gstatic.com/firebasejs/11.6.1/firebase-firestore.js";
        import { setLogLevel } from "https://www.gstatic.com/firebasejs/11.6.1/firebase-firestore.js";

        // Global variables provided by the environment
        const appId = typeof __app_id !== 'undefined' ? __app_id : 'default-app-id';
        const firebaseConfig = JSON.parse(typeof __firebase_config !== 'undefined' ? __firebase_config : '{}');
        const initialAuthToken = typeof __initial_auth_token !== 'undefined' ? __initial_auth_token : null;

        // Initialize Firebase
        const app = initializeApp(firebaseConfig);
        const auth = getAuth(app);
        const db = getFirestore(app);
        setLogLevel('debug'); // Enable debug logging for Firestore

        // Global state management
        window.appState = {
            db,
            auth,
            userId: null,
            products: [],
            cartItems: [],
            orders: [],
            accountDetails: {},
            isAuthReady: false,
        };
        
        // Data for Maharashtrian products
        const maharashtrianProducts = [
            { name: "Puran Poli", price: 50, description: "A sweet flatbread stuffed with a jaggery and lentil mixture." },
            { name: "Misal Pav", price: 80, description: "A spicy curry of sprouted lentils topped with farsan and served with pav." },
            { name: "Vada Pav", price: 20, description: "A deep-fried potato fritter served in a bread bun with chutney." },
            { name: "Sabudana Khichdi", price: 60, description: "A fasting dish made from sago pearls, potatoes, and peanuts." },
            { name: "Pav Bhaji", price: 100, description: "A spicy vegetable curry served with a buttered bread roll." },
            { name: "Zunka Bhakri", price: 70, description: "A traditional dish of gram flour curry served with a rustic flatbread." },
            { name: "Thalipeeth", price: 40, description: "A savory multi-grain flatbread often served with yogurt." },
            { name: "Bharli Vangi", price: 120, description: "Small eggplants stuffed with a spicy groundnut masala." },
            { name: "Kothimbir Vadi", price: 50, description: "Savory cakes made from coriander and gram flour, steamed and fried." },
            { name: "Shrikhand", price: 90, description: "A sweet dish made from strained yogurt, flavored with saffron and cardamom." },
            { name: "Ukadiche Modak", price: 30, description: "Steamed sweet dumplings with a coconut and jaggery filling." },
            { name: "Batata Vada", price: 20, description: "The famous potato vada, a key component of vada pav." },
            { name: "Sheera", price: 45, description: "A sweet semolina pudding, often served as breakfast or dessert." },
            { name: "Aamras", price: 80, description: "A thick, sweet pulp made from fresh mangoes." },
            { name: "Piyush", price: 60, description: "A creamy, sweet drink made from shrikhand and buttermilk." },
            { name: "Dal Bati Churma", price: 160, description: "A classic dish from Rajasthan, popular in Maharashtra. Lentils, baked bread balls, and a sweet crumble." },
            { name: "Pohe", price: 50, description: "A light and healthy breakfast dish made from flattened rice." },
            { name: "Puran Poli with Ghee", price: 60, description: "Sweet flatbread served with a generous dollop of clarified butter." },
            { name: "Spicy Shev Bhaji", price: 110, description: "A flavorful curry with crunchy fried gram flour noodles (shev)." },
            { name: "Kanda Poha", price: 55, description: "A popular breakfast snack with onions and poha." },
            { name: "Khamang Kakdi", price: 40, description: "A refreshing salad of cucumber, roasted peanuts, and spices." },
            { name: "Alu Wadi", price: 45, description: "Steamed and fried rolls made from Colocasia leaves." },
            { name: "Masale Bhat", price: 90, description: "A fragrant and spiced rice dish with vegetables." },
            { name: "Mango Lassi", price: 70, description: "A sweet, creamy drink made with mango pulp and yogurt." },
            { name: "Sol Kadhi", price: 50, description: "A traditional Konkan drink made from coconut milk and kokum." }
        ];

        // Global DOM Elements
        const productList = document.getElementById('product-list');
        const cartBtn = document.getElementById('cart-btn');
        const cartModal = document.getElementById('cart-modal');
        const cartItemsContainer = document.getElementById('cart-items');
        const cartTotalDisplay = document.getElementById('cart-total');
        const cartSubtotalDisplay = document.getElementById('cart-subtotal');
        const cartCountDisplay = document.getElementById('cart-count');
        const messageBox = document.getElementById('message-box');
        const accountBtn = document.getElementById('account-btn');
        const ordersBtn = document.getElementById('orders-btn');
        const ordersModal = document.getElementById('orders-modal');
        const ordersList = document.getElementById('orders-list');
        const accountModal = document.getElementById('account-modal');
        const accountForm = document.getElementById('account-form');
        const productSearchInput = document.getElementById('product-search');
        const couponCodeInput = document.getElementById('coupon-code');
        const applyCouponBtn = document.getElementById('apply-coupon-btn');
        const couponMessage = document.getElementById('coupon-message');
        const checkoutBtn = document.getElementById('checkout-btn');

        const couponCodes = {
            'AARYA10': 0.10,
        };

        let currentDiscount = 0;
        
        // Functions to manage state and UI (moved to top of script)
        function showMessage(text) {
            messageBox.innerText = text;
            messageBox.classList.add('show');
            setTimeout(() => {
                messageBox.classList.remove('show');
            }, 3000);
        }

        async function saveCartToFirestore() {
            const { db, userId, cartItems } = window.appState;
            if (!db || !userId) {
                console.error("Firestore not initialized or user not authenticated.");
                return;
            }
            try {
                const docRef = doc(db, `artifacts/${appId}/users/${userId}/cart/items`);
                await setDoc(docRef, { items: cartItems });
                console.log("Cart saved to Firestore!");
            } catch (e) {
                console.error("Error saving cart:", e);
            }
        }

        async function saveOrderToFirestore(orderData) {
            const { db, userId } = window.appState;
            if (!db || !userId) {
                console.error("Firestore not initialized or user not authenticated.");
                return;
            }
            try {
                const ordersCollectionRef = collection(db, `artifacts/${appId}/users/${userId}/orders`);
                await addDoc(ordersCollectionRef, orderData);
                console.log("Order saved to Firestore!");
            } catch (e) {
                console.error("Error saving order:", e);
            }
        }

        function renderProducts(products) {
            productList.innerHTML = '';
            if (products.length === 0) {
                productList.innerHTML = `<p class="text-center text-gray-500 col-span-1 sm:col-span-2 lg:col-span-3">No products found. Please try a different search.</p>`;
                return;
            }
            products.forEach((product) => {
                const productCard = document.createElement('div');
                productCard.className = 'bg-white rounded-xl shadow-lg hover:shadow-xl transition-shadow duration-300 overflow-hidden';
                productCard.innerHTML = `
                    <img src="https://placehold.co/600x400/F9E6C3/7E3200?text=${encodeURIComponent(product.name.replace(/ /g, '+'))}" 
                         onerror="this.src='https://placehold.co/600x400/cccccc/333333?text=Image+Unavailable';" 
                         alt="${product.name}" class="w-full h-48 object-cover">
                    <div class="p-6">
                        <h3 class="text-xl font-semibold text-red-800 mb-2">${product.name}</h3>
                        <p class="text-gray-600 text-sm mb-4">${product.description}</p>
                        <div class="flex flex-col sm:flex-row justify-between items-center space-y-2 sm:space-y-0 sm:space-x-2">
                            <span class="text-2xl font-bold text-gray-900">₹ ${product.price}</span>
                            <div class="flex space-x-2">
                                <button class="add-to-cart-btn bg-red-600 text-white px-4 py-2 rounded-full font-semibold hover:bg-red-700 transition-colors shadow-md">Add to Cart</button>
                            </div>
                        </div>
                    </div>
                `;
                productList.appendChild(productCard);
            });
        }

        function calculateCartTotals() {
            const subtotal = window.appState.cartItems.reduce((sum, item) => sum + item.price, 0);
            const total = subtotal * (1 - currentDiscount);
            return { subtotal, total };
        }

        function renderCart() {
            cartItemsContainer.innerHTML = '';
            let { subtotal, total } = calculateCartTotals();

            if (window.appState.cartItems.length === 0) {
                cartItemsContainer.innerHTML = '<p class="text-center text-gray-500">Your cart is empty.</p>';
            } else {
                window.appState.cartItems.forEach(item => {
                    const cartItem = document.createElement('div');
                    cartItem.className = 'flex justify-between items-center p-2 bg-gray-50 rounded-lg shadow-sm';
                    cartItem.innerHTML = `
                        <span class="font-medium">${item.name}</span>
                        <span class="font-semibold">₹ ${item.price}</span>
                    `;
                    cartItemsContainer.appendChild(cartItem);
                });
            }

            cartSubtotalDisplay.innerText = `₹ ${subtotal.toFixed(2)}`;
            cartTotalDisplay.innerText = `₹ ${total.toFixed(2)}`;
            cartCountDisplay.innerText = window.appState.cartItems.length;
        }

        function renderAccountDetails() {
            const { name, email, mobile, address } = window.appState.accountDetails;
            document.getElementById('name').value = name || '';
            document.getElementById('email').value = email || '';
            document.getElementById('mobile').value = mobile || '';
            document.getElementById('address').value = address || '';
        }

        function renderOrders() {
            ordersList.innerHTML = '';
            if (window.appState.orders.length === 0) {
                ordersList.innerHTML = `<p class="text-center text-gray-500">You have no past orders.</p>`;
                return;
            }

            window.appState.orders.forEach(order => {
                const orderDate = order.timestamp ? new Date(order.timestamp.toMillis()).toLocaleString() : 'N/A';
                const orderTotal = order.items.reduce((sum, item) => sum + item.price, 0);
                const orderCard = document.createElement('div');
                orderCard.className = 'bg-white rounded-xl shadow-lg p-4';
                orderCard.innerHTML = `
                    <h4 class="font-bold text-lg mb-2">Order ID: <span class="text-sm font-normal">${order.id}</span></h4>
                    <p class="text-sm text-gray-600 mb-2">Date: ${orderDate}</p>
                    <p class="font-semibold text-md mb-2">Total: ₹ ${orderTotal.toFixed(2)}</p>
                    <div class="space-y-1">
                        ${order.items.map(item => `<p class="text-sm text-gray-500">- ${item.name} (₹ ${item.price})</p>`).join('')}
                    </div>
                `;
                ordersList.appendChild(orderCard);
            });
        }
        
        // Handle user authentication state
        onAuthStateChanged(auth, async (user) => {
            if (user) {
                window.appState.userId = user.uid;
                console.log("Signed in with user ID:", window.appState.userId);

                // Display user ID in the header
                document.getElementById('user-id-display').innerText = `User ID: ${window.appState.userId}`;
                document.getElementById('account-user-id').innerText = window.appState.userId;
                
                // Listen for changes to the user's profile document
                const userDocRef = doc(db, `artifacts/${appId}/users/${window.appState.userId}/profile/details`);
                onSnapshot(userDocRef, (docSnap) => {
                    if (docSnap.exists()) {
                        window.appState.accountDetails = docSnap.data();
                        renderAccountDetails();
                    } else {
                        window.appState.accountDetails = {};
                    }
                }, (error) => {
                console.error("Error listening to user data:", error);
                });

                // Listen for changes to the user's cart
                const cartDocRef = doc(db, `artifacts/${appId}/users/${window.appState.userId}/cart/items`);
                onSnapshot(cartDocRef, (docSnap) => {
                    if (docSnap.exists() && docSnap.data().items) {
                        window.appState.cartItems = docSnap.data().items;
                    } else {
                        window.appState.cartItems = [];
                    }
                    renderCart();
                }, (error) => {
                    console.error("Error listening to cart data:", error);
                });

                // Listen for changes to the user's orders
                const ordersCollectionRef = collection(db, `artifacts/${appId}/users/${window.appState.userId}/orders`);
                onSnapshot(ordersCollectionRef, (snapshot) => {
                    const orders = snapshot.docs.map(doc => ({ id: doc.id, ...doc.data() }));
                    // Sort orders by timestamp descending
                    window.appState.orders = orders.sort((a, b) => (b.timestamp?.toDate() || 0) - (a.timestamp?.toDate() || 0));
                    renderOrders();
                }, (error) => {
                    console.error("Error listening to orders data:", error);
                });

            } else {
                console.log("No user signed in. Signing in anonymously.");
                try {
                    if (initialAuthToken) {
                        await signInWithCustomToken(auth, initialAuthToken);
                        console.log("Signed in with custom token.");
                    } else {
                        await signInAnonymously(auth);
                        console.log("Signed in anonymously.");
                    }
                } catch (error) {
                    console.error("Firebase auth error:", error);
                }
            }
            window.appState.isAuthReady = true;
        });
    </script>
    <style>
        body {
            font-family: 'Inter', sans-serif;
            background-color: #fdfaf5;
        }
        .message-box {
            position: fixed;
            top: 20px;
            right: 20px;
            z-index: 1000;
            padding: 1rem 1.5rem;
            border-radius: 8px;
            background-color: #4ade80; /* Green-500 */
            color: white;
            box-shadow: 0 4px 12px rgba(0, 0, 0, 0.1);
            transition: transform 0.3s ease-in-out, opacity 0.3s ease-in-out;
            opacity: 0;
            transform: translateY(-20px);
        }
        .message-box.show {
            opacity: 1;
            transform: translateY(0);
        }
        /* Modal styles */
        .modal {
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            background-color: rgba(0, 0, 0, 0.5);
            display: none;
            justify-content: center;
            align-items: center;
            z-index: 2000;
        }
        .modal-content {
            background: white;
            padding: 2rem;
            border-radius: 12px;
            box-shadow: 0 8px 30px rgba(0, 0, 0, 0.2);
            position: relative;
            max-width: 90%;
            max-height: 90%;
            overflow-y: auto;
        }
    </style>
</head>
<body class="bg-gray-50 text-gray-800">

    <!-- Message Box for "Add to Cart" -->
    <div id="message-box" class="message-box"></div>

    <!-- Header -->
    <header class="bg-white shadow-sm sticky top-0 z-50">
        <div class="container mx-auto px-4 py-4 flex flex-col sm:flex-row justify-between items-center space-y-4 sm:space-y-0">
            <a href="#" class="text-2xl font-bold text-red-700">Aarya's Kitchen</a>
            <div class="flex items-center space-x-4">
                <div class="relative w-full sm:w-80">
                    <input type="text" id="product-search" placeholder="Search for a dish..." class="w-full pl-4 pr-10 py-2 rounded-full border border-gray-300 focus:outline-none focus:ring-2 focus:ring-red-500">
                    <svg class="absolute right-3 top-1/2 -translate-y-1/2 h-5 w-5 text-gray-400" fill="none" viewBox="0 0 24 24" stroke="currentColor">
                        <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M21 21l-6-6m2-5a7 7 0 11-14 0 7 7 0 0114 0z"></path>
                    </svg>
                </div>
                <span id="user-id-display" class="text-sm text-gray-500 hidden sm:block truncate">User ID: N/A</span>
                <button id="account-btn" class="text-gray-600 hover:text-red-700 transition-colors font-medium">My Account</button>
                <button id="orders-btn" class="text-gray-600 hover:text-red-700 transition-colors font-medium">My Orders</button>
                <button id="cart-btn" class="relative text-gray-600 hover:text-red-700 transition-colors font-medium">
                    Cart
                    <span id="cart-count" class="absolute -top-2 -right-2 bg-red-500 text-white text-xs font-bold rounded-full h-5 w-5 flex items-center justify-center">0</span>
                </button>
            </div>
        </div>
    </header>

    <!-- Hero Section -->
    <section class="bg-gradient-to-r from-red-100 to-orange-100 py-16 sm:py-24 text-center">
        <div class="container mx-auto px-4">
            <h1 class="text-4xl sm:text-5xl lg:text-6xl font-extrabold text-red-800 leading-tight">Authentic Maharashtrian Delicacies</h1>
            <p class="mt-4 text-lg sm:text-xl text-red-700">Taste the heart of Maharashtra, right here at Aarya's Kitchen.</p>
        </div>
    </section>

    <!-- Products Section -->
    <main class="container mx-auto px-4 py-12">
        <h2 class="text-3xl font-bold text-center text-red-700 mb-10">Our Specialties</h2>
        <div id="product-list" class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-8">
            <!-- Products will be dynamically added here by JavaScript -->
        </div>
    </main>

    <!-- Footer -->
    <footer class="bg-red-800 text-gray-100 py-8">
        <div class="container mx-auto px-4 text-center">
            <p>&copy; 2024 Aarya's Kitchen. All rights reserved.</p>
        </div>
    </footer>

    <!-- Cart Modal -->
    <div id="cart-modal" class="modal">
        <div class="modal-content w-full sm:w-2/3 lg:w-1/2">
            <h2 class="text-2xl font-bold text-red-700 mb-4">Your Cart</h2>
            <div id="cart-items" class="space-y-4">
                <!-- Cart items will be dynamically rendered here -->
            </div>
            <div class="mt-6 pt-4 border-t border-gray-200">
                <div class="flex justify-between items-center text-xl font-bold text-gray-900">
                    <span>Subtotal:</span>
                    <span id="cart-subtotal">₹ 0</span>
                </div>
                <!-- Coupon Code Section -->
                <div class="mt-4">
                    <label for="coupon-code" class="block text-sm font-medium text-gray-700">Have a coupon code?</label>
                    <div class="flex mt-1">
                        <input type="text" id="coupon-code" placeholder="Enter coupon code" class="flex-1 rounded-md border-gray-300 shadow-sm focus:border-red-500 focus:ring focus:ring-red-500 focus:ring-opacity-50 p-2">
                        <button id="apply-coupon-btn" class="ml-2 bg-gray-200 text-gray-800 px-4 py-2 rounded-md font-semibold hover:bg-gray-300 transition-colors">Apply</button>
                    </div>
                </div>
                 <div id="coupon-message" class="text-sm mt-2"></div>
                
                <div class="flex justify-between items-center text-xl font-bold text-gray-900 mt-4">
                    <span>Total:</span>
                    <span id="cart-total">₹ 0</span>
                </div>
                 <!-- Payment Options -->
                <div class="mt-6">
                    <h3 class="text-lg font-bold text-gray-800 mb-2">Payment Options</h3>
                    <div class="space-y-2">
                        <label class="flex items-center space-x-2">
                            <input type="radio" name="payment-method" value="card" class="text-red-600 focus:ring-red-500" checked>
                            <span>Credit/Debit Card</span>
                        </label>
                        <label class="flex items-center space-x-2">
                            <input type="radio" name="payment-method" value="cod" class="text-red-600 focus:ring-red-500">
                            <span>Cash on Delivery (COD)</span>
                        </label>
                    </div>
                </div>
                 <button id="checkout-btn" class="w-full mt-6 bg-red-600 text-white px-6 py-3 rounded-full font-semibold hover:bg-red-700 transition-colors shadow-md">Pay Now</button>
            </div>
            <button class="absolute top-4 right-4 text-gray-500 hover:text-gray-800 text-2xl" onclick="document.getElementById('cart-modal').style.display='none';">&times;</button>
        </div>
    </div>

    <!-- Account Modal -->
    <div id="account-modal" class="modal">
        <div class="modal-content w-full sm:w-1/2">
            <h2 class="text-2xl font-bold text-red-700 mb-4">My Account</h2>
            <div id="account-info" class="mb-4">
                <p class="text-sm font-semibold text-gray-600 mb-2">Logged in as: <span id="account-user-id" class="font-normal truncate">N/A</span></p>
                <form id="account-form" class="space-y-4">
                    <div>
                        <label for="name" class="block text-sm font-medium text-gray-700">Name</label>
                        <input type="text" id="name" name="name" class="mt-1 block w-full rounded-md border-gray-300 shadow-sm focus:border-red-500 focus:ring focus:ring-red-500 focus:ring-opacity-50 p-2">
                    </div>
                    <div>
                        <label for="email" class="block text-sm font-medium text-gray-700">Email</label>
                        <input type="email" id="email" name="email" class="mt-1 block w-full rounded-md border-gray-300 shadow-sm focus:border-red-500 focus:ring focus:ring-red-500 focus:ring-opacity-50 p-2">
                    </div>
                    <div>
                        <label for="mobile" class="block text-sm font-medium text-gray-700">Mobile Number</label>
                        <input type="tel" id="mobile" name="mobile" class="mt-1 block w-full rounded-md border-gray-300 shadow-sm focus:border-red-500 focus:ring focus:ring-red-500 focus:ring-opacity-50 p-2">
                    </div>
                    <div>
                        <label for="address" class="block text-sm font-medium text-gray-700">Address</label>
                        <textarea id="address" name="address" rows="3" class="mt-1 block w-full rounded-md border-gray-300 shadow-sm focus:border-red-500 focus:ring focus:ring-red-500 focus:ring-opacity-50 p-2"></textarea>
                    </div>
                    <button type="submit" class="w-full bg-red-600 text-white px-4 py-2 rounded-full font-semibold hover:bg-red-700 transition-colors">Save Details</button>
                </form>
            </div>
            <button class="absolute top-4 right-4 text-gray-500 hover:text-gray-800 text-2xl" onclick="document.getElementById('account-modal').style.display='none';">&times;</button>
        </div>
    </div>

    <!-- My Orders Modal -->
    <div id="orders-modal" class="modal">
        <div class="modal-content w-full sm:w-2/3 lg:w-1/2">
            <h2 class="text-2xl font-bold text-red-700 mb-4">My Orders</h2>
            <div id="orders-list" class="space-y-4">
                <!-- Orders will be dynamically rendered here -->
            </div>
            <button class="absolute top-4 right-4 text-gray-500 hover:text-gray-800 text-2xl" onclick="document.getElementById('orders-modal').style.display='none';">&times;</button>
        </div>
    </div>

    <script type="module">
        // Global DOM Elements
        const productList = document.getElementById('product-list');
        const cartBtn = document.getElementById('cart-btn');
        const cartModal = document.getElementById('cart-modal');
        const cartItemsContainer = document.getElementById('cart-items');
        const cartTotalDisplay = document.getElementById('cart-total');
        const cartSubtotalDisplay = document.getElementById('cart-subtotal');
        const cartCountDisplay = document.getElementById('cart-count');
        const messageBox = document.getElementById('message-box');
        const accountBtn = document.getElementById('account-btn');
        const ordersBtn = document.getElementById('orders-btn');
        const ordersModal = document.getElementById('orders-modal');
        const ordersList = document.getElementById('orders-list');
        const accountModal = document.getElementById('account-modal');
        const accountForm = document.getElementById('account-form');
        const productSearchInput = document.getElementById('product-search');
        const couponCodeInput = document.getElementById('coupon-code');
        const applyCouponBtn = document.getElementById('apply-coupon-btn');
        const couponMessage = document.getElementById('coupon-message');
        const checkoutBtn = document.getElementById('checkout-btn');

        const couponCodes = {
            'AARYA10': 0.10,
        };

        let currentDiscount = 0;
        
        // Functions to manage state and UI (moved to top of script)
        function showMessage(text) {
            messageBox.innerText = text;
            messageBox.classList.add('show');
            setTimeout(() => {
                messageBox.classList.remove('show');
            }, 3000);
        }

        async function saveCartToFirestore() {
            const { db, userId, cartItems } = window.appState;
            if (!db || !userId) {
                console.error("Firestore not initialized or user not authenticated.");
                return;
            }
            try {
                const docRef = doc(db, `artifacts/${appId}/users/${userId}/cart/items`);
                await setDoc(docRef, { items: cartItems });
                console.log("Cart saved to Firestore!");
            } catch (e) {
                console.error("Error saving cart:", e);
            }
        }

        async function saveOrderToFirestore(orderData) {
            const { db, userId } = window.appState;
            if (!db || !userId) {
                console.error("Firestore not initialized or user not authenticated.");
                return;
            }
            try {
                const ordersCollectionRef = collection(db, `artifacts/${appId}/users/${userId}/orders`);
                await addDoc(ordersCollectionRef, orderData);
                console.log("Order saved to Firestore!");
            } catch (e) {
                console.error("Error saving order:", e);
            }
        }

        function renderProducts(products) {
            productList.innerHTML = '';
            if (products.length === 0) {
                productList.innerHTML = `<p class="text-center text-gray-500 col-span-1 sm:col-span-2 lg:col-span-3">No products found. Please try a different search.</p>`;
                return;
            }
            products.forEach((product) => {
                const productCard = document.createElement('div');
                productCard.className = 'bg-white rounded-xl shadow-lg hover:shadow-xl transition-shadow duration-300 overflow-hidden';
                productCard.innerHTML = `
                    <img src="https://placehold.co/600x400/F9E6C3/7E3200?text=${encodeURIComponent(product.name.replace(/ /g, '+'))}" 
                         onerror="this.src='https://placehold.co/600x400/cccccc/333333?text=Image+Unavailable';" 
                         alt="${product.name}" class="w-full h-48 object-cover">
                    <div class="p-6">
                        <h3 class="text-xl font-semibold text-red-800 mb-2">${product.name}</h3>
                        <p class="text-gray-600 text-sm mb-4">${product.description}</p>
                        <div class="flex flex-col sm:flex-row justify-between items-center space-y-2 sm:space-y-0 sm:space-x-2">
                            <span class="text-2xl font-bold text-gray-900">₹ ${product.price}</span>
                            <div class="flex space-x-2">
                                <button class="add-to-cart-btn bg-red-600 text-white px-4 py-2 rounded-full font-semibold hover:bg-red-700 transition-colors shadow-md">Add to Cart</button>
                            </div>
                        </div>
                    </div>
                `;
                productList.appendChild(productCard);
            });
        }

        function calculateCartTotals() {
            const subtotal = window.appState.cartItems.reduce((sum, item) => sum + item.price, 0);
            const total = subtotal * (1 - currentDiscount);
            return { subtotal, total };
        }

        function renderCart() {
            cartItemsContainer.innerHTML = '';
            let { subtotal, total } = calculateCartTotals();

            if (window.appState.cartItems.length === 0) {
                cartItemsContainer.innerHTML = '<p class="text-center text-gray-500">Your cart is empty.</p>';
            } else {
                window.appState.cartItems.forEach(item => {
                    const cartItem = document.createElement('div');
                    cartItem.className = 'flex justify-between items-center p-2 bg-gray-50 rounded-lg shadow-sm';
                    cartItem.innerHTML = `
                        <span class="font-medium">${item.name}</span>
                        <span class="font-semibold">₹ ${item.price}</span>
                    `;
                    cartItemsContainer.appendChild(cartItem);
                });
            }

            cartSubtotalDisplay.innerText = `₹ ${subtotal.toFixed(2)}`;
            cartTotalDisplay.innerText = `₹ ${total.toFixed(2)}`;
            cartCountDisplay.innerText = window.appState.cartItems.length;
        }

        function renderAccountDetails() {
            const { name, email, mobile, address } = window.appState.accountDetails;
            document.getElementById('name').value = name || '';
            document.getElementById('email').value = email || '';
            document.getElementById('mobile').value = mobile || '';
            document.getElementById('address').value = address || '';
        }

        function renderOrders() {
            ordersList.innerHTML = '';
            if (window.appState.orders.length === 0) {
                ordersList.innerHTML = `<p class="text-center text-gray-500">You have no past orders.</p>`;
                return;
            }

            window.appState.orders.forEach(order => {
                const orderDate = order.timestamp ? new Date(order.timestamp.toMillis()).toLocaleString() : 'N/A';
                const orderTotal = order.items.reduce((sum, item) => sum + item.price, 0);
                const orderCard = document.createElement('div');
                orderCard.className = 'bg-white rounded-xl shadow-lg p-4';
                orderCard.innerHTML = `
                    <h4 class="font-bold text-lg mb-2">Order ID: <span class="text-sm font-normal">${order.id}</span></h4>
                    <p class="text-sm text-gray-600 mb-2">Date: ${orderDate}</p>
                    <p class="font-semibold text-md mb-2">Total: ₹ ${orderTotal.toFixed(2)}</p>
                    <div class="space-y-1">
                        ${order.items.map(item => `<p class="text-sm text-gray-500">- ${item.name} (₹ ${item.price})</p>`).join('')}
                    </div>
                `;
                ordersList.appendChild(orderCard);
            });
        }
        
        // Handle user authentication state
        onAuthStateChanged(auth, async (user) => {
            if (user) {
                window.appState.userId = user.uid;
                console.log("Signed in with user ID:", window.appState.userId);

                // Display user ID in the header
                document.getElementById('user-id-display').innerText = `User ID: ${window.appState.userId}`;
                document.getElementById('account-user-id').innerText = window.appState.userId;
                
                // Listen for changes to the user's profile document
                const userDocRef = doc(db, `artifacts/${appId}/users/${window.appState.userId}/profile/details`);
                onSnapshot(userDocRef, (docSnap) => {
                    if (docSnap.exists()) {
                        window.appState.accountDetails = docSnap.data();
                        renderAccountDetails();
                    } else {
                        window.appState.accountDetails = {};
                    }
                }, (error) => {
                console.error("Error listening to user data:", error);
                });

                // Listen for changes to the user's cart
                const cartDocRef = doc(db, `artifacts/${appId}/users/${window.appState.userId}/cart/items`);
                onSnapshot(cartDocRef, (docSnap) => {
                    if (docSnap.exists() && docSnap.data().items) {
                        window.appState.cartItems = docSnap.data().items;
                    } else {
                        window.appState.cartItems = [];
                    }
                    renderCart();
                }, (error) => {
                    console.error("Error listening to cart data:", error);
                });

                // Listen for changes to the user's orders
                const ordersCollectionRef = collection(db, `artifacts/${appId}/users/${window.appState.userId}/orders`);
                onSnapshot(ordersCollectionRef, (snapshot) => {
                    const orders = snapshot.docs.map(doc => ({ id: doc.id, ...doc.data() }));
                    // Sort orders by timestamp descending
                    window.appState.orders = orders.sort((a, b) => (b.timestamp?.toDate() || 0) - (a.timestamp?.toDate() || 0));
                    renderOrders();
                }, (error) => {
                    console.error("Error listening to orders data:", error);
                });

            } else {
                console.log("No user signed in. Signing in anonymously.");
                try {
                    if (initialAuthToken) {
                        await signInWithCustomToken(auth, initialAuthToken);
                        console.log("Signed in with custom token.");
                    } else {
                        await signInAnonymously(auth);
                        console.log("Signed in anonymously.");
                    }
                } catch (error) {
                    console.error("Firebase auth error:", error);
                }
            }
            window.appState.isAuthReady = true;
        });

        // Event Listeners
        document.addEventListener('DOMContentLoaded', () => {
            renderProducts(maharashtrianProducts);

            // Event delegation for "Add to Cart" button
            productList.addEventListener('click', async (event) => {
                const target = event.target;
                if (target.classList.contains('add-to-cart-btn')) {
                    const productCard = target.closest('.bg-white');
                    const productName = productCard.querySelector('h3').innerText;
                    const product = maharashtrianProducts.find(p => p.name === productName);
                    window.appState.cartItems.push(product);
                    showMessage(`${product.name} added to cart!`);
                    renderCart();
                    saveCartToFirestore();
                }
            });

            cartBtn.addEventListener('click', () => {
                cartModal.style.display = 'flex';
                renderCart();
            });

            ordersBtn.addEventListener('click', () => {
                ordersModal.style.display = 'flex';
                renderOrders();
            });

            accountBtn.addEventListener('click', () => {
                accountModal.style.display = 'flex';
                renderAccountDetails();
            });

            accountForm.addEventListener('submit', async (event) => {
                event.preventDefault();
                const { db, userId } = window.appState;
                if (!db || !userId) {
                    showMessage("Error: Not authenticated. Please refresh.");
                    return;
                }
                const name = document.getElementById('name').value;
                const email = document.getElementById('email').value;
                const mobile = document.getElementById('mobile').value;
                const address = document.getElementById('address').value;

                try {
                    const docRef = doc(db, `artifacts/${appId}/users/${userId}/profile/details`);
                    await setDoc(docRef, { name, email, mobile, address }, { merge: true });
                    showMessage("Account details saved successfully!");
                    accountModal.style.display = 'none';
                } catch (e) {
                    console.error("Error saving document:", e);
                    showMessage("Error saving details. Check console.");
                }
            });

            applyCouponBtn.addEventListener('click', () => {
                const couponCode = couponCodeInput.value.trim().toUpperCase();
                if (couponCodes[couponCode]) {
                    currentDiscount = couponCodes[couponCode];
                    couponMessage.innerText = `Coupon applied! You get ${currentDiscount * 100}% off.`;
                    couponMessage.className = 'text-sm mt-2 text-green-600';
                } else {
                    currentDiscount = 0;
                    couponMessage.innerText = 'Invalid coupon code.';
                    couponMessage.className = 'text-sm mt-2 text-red-600';
                }
                renderCart();
            });

            checkoutBtn.addEventListener('click', async () => {
                // Add a try-catch block for better error handling
                try {
                    // Explicitly check for authentication
                    const { db, userId } = window.appState;
                    if (!db || !userId) {
                        showMessage("Please wait, connecting to the server...");
                        return;
                    }

                    const { cartItems } = window.appState;
                    if (cartItems.length === 0) {
                        showMessage("Your cart is empty. Add some items first!");
                        return;
                    }

                    // Display a message while the order is being processed
                    showMessage("Processing your order...");

                    const orderTotal = calculateCartTotals().total;
                    const orderData = {
                        items: cartItems,
                        total: orderTotal,
                        paymentMethod: document.querySelector('input[name="payment-method"]:checked').value,
                        timestamp: serverTimestamp()
                    };

                    // Save order to Firestore
                    await saveOrderToFirestore(orderData);

                    // Clear the local cart state and firestore cart document
                    window.appState.cartItems = [];
                    await setDoc(doc(db, `artifacts/${appId}/users/${userId}/cart/items`), { items: [] });
                    
                    // Clear coupon state
                    couponCodeInput.value = '';
                    couponMessage.innerText = '';
                    currentDiscount = 0;

                    showMessage("Order placed successfully!");
                    cartModal.style.display = 'none';
                    renderCart();
                } catch (e) {
                    console.error("Checkout failed:", e);
                    showMessage("An error occurred during checkout. Please try again.");
                }
            });

            // Search functionality
            productSearchInput.addEventListener('input', (event) => {
                const query = event.target.value.toLowerCase();
                const filteredProducts = maharashtrianProducts.filter(product =>
                    product.name.toLowerCase().includes(query)
                );
                renderProducts(filteredProducts);
            });
        });
    </script>
</body>
</html>
