!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Mom's Dynamic Current Account Diary</title>
    <style>
        :root {
            --primary: #2563eb;
            --success: #16a34a;
            --danger: #dc2626;
            --bg: #f8fafc;
            --card: #ffffff;
            --text: #1e293b;
            --note-bg: #fef9c3;
        }
        body {
            font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif;
            background-color: var(--bg);
            color: var(--text);
            margin: 0;
            padding: 20px;
        }
        .container {
            max-width: 600px;
            margin: 0 auto;
        }
        h1 { text-align: center; color: var(--primary); margin-bottom: 5px; }
        p.subtitle { text-align: center; color: #64748b; margin-top: 0; margin-bottom: 25px; }
        
        /* Timeframe Filter Buttons */
        .filter-bar {
            display: grid;
            grid-template-columns: repeat(4, 1fr);
            gap: 8px;
            margin-bottom: 20px;
        }
        .filter-btn {
            padding: 10px;
            background: #e2e8f0;
            border: none;
            border-radius: 6px;
            font-size: 14px;
            font-weight: 600;
            cursor: pointer;
            color: #475569;
            transition: all 0.2s;
        }
        .filter-btn.active {
            background: var(--primary);
            color: white;
        }

        .grid {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 15px;
            margin-bottom: 20px;
        }
        .card {
            background: var(--card);
            padding: 15px;
            border-radius: 12px;
            box-shadow: 0 4px 6px -1px rgba(0,0,0,0.05);
            text-align: center;
            margin-bottom: 20px;
        }
        .card h3 { margin: 0 0 10px 0; font-size: 14px; text-transform: uppercase; color: #64748b; }
        .card p { margin: 0; font-size: 24px; font-weight: bold; }
        .surplus { color: var(--success); }
        .deficit { color: var(--danger); }
        
        form {
            background: var(--card);
            padding: 20px;
            border-radius: 12px;
            box-shadow: 0 4px 6px -1px rgba(0,0,0,0.05);
            margin-bottom: 20px;
        }
        .form-group {
            margin-bottom: 15px;
        }
        label { display: block; margin-bottom: 5px; font-weight: 500; }
        input, select, textarea {
            width: 100%;
            padding: 10px;
            border: 1px solid #cbd5e1;
            border-radius: 6px;
            box-sizing: border-box;
            font-size: 16px;
            font-family: inherit;
        }
        .btn {
            width: 100%;
            padding: 12px;
            color: white;
            border: none;
            border-radius: 6px;
            font-size: 16px;
            font-weight: bold;
            cursor: pointer;
        }
        .btn-primary { background: var(--primary); }
        .btn-primary:hover { background: #1d4ed8; }
        
        .log-list {
            background: var(--card);
            border-radius: 12px;
            padding: 15px;
            box-shadow: 0 4px 6px -1px rgba(0,0,0,0.05);
            margin-bottom: 20px;
        }
        .log-item, .note-item {
            display: flex;
            justify-content: space-between;
            align-items: center;
            padding: 12px 0;
            border-bottom: 1px solid #e2e8f0;
        }
        .log-item:last-child, .note-item:last-child { border-bottom: none; }
        .item-details { display: flex; flex-direction: column; }
        .item-date { font-size: 12px; color: #94a3b8; margin-top: 2px; }
        .item-name { font-weight: 500; }
        
        .item-actions {
            display: flex;
            align-items: center;
            gap: 8px;
        }
        .delete-btn {
            background: #fee2e2;
            color: var(--danger);
            border: none;
            border-radius: 4px;
            padding: 6px 10px;
            font-size: 12px;
            font-weight: bold;
            cursor: pointer;
        }
        .edit-btn {
            background: #e0f2fe;
            color: #0284c7;
            border: none;
            border-radius: 4px;
            padding: 6px 10px;
            font-size: 12px;
            font-weight: bold;
            cursor: pointer;
        }

        .note-item {
            background: var(--note-bg);
            padding: 12px;
            border-radius: 8px;
            margin-bottom: 10px;
            border-left: 4px solid #eab308;
            border-bottom: none;
        }
        .note-text { white-space: pre-wrap; word-break: break-word; font-size: 14px; font-weight: 500; }
    </style>
</head>
<body>
<div id="auth-screen" class="container">
  
    <h1>Financial Mirror</h1>
    <p class="subtitle">Understand your money. Understand your decisions.</p>

    <div id="register-section">
        <h2>Create Account</h2>

        <form id="register-form">
            <div class="form-group">
                <label for="register-name">Display Name</label>
                <input type="text" id="register-name" required>
            </div>

            <div class="form-group">
                <label for="register-email">Email</label>
                <input type="email" id="register-email" required>
            </div>

            <div class="form-group">
                <label for="register-password">Password</label>
                <input type="password" id="register-password" minlength="8" required>
            </div>

            <button type="submit">Create Account</button>
        </form>

        <p>Already registered?
            <button type="button" id="show-login">Sign In</button>
        </p>
    </div>

    <div id="login-section" style="display:none;">
        <h2>Welcome Back</h2>

        <form id="login-form">
            <div class="form-group">
                <label for="login-email">Email</label>
                <input type="email" id="login-email" required>
            </div>

            <div class="form-group">
                <label for="login-password">Password</label>
                <input type="password" id="login-password" required>
            </div>

            <button type="submit">Sign In</button>
        </form>

        <p>New here?
            <button type="button" id="show-register">Create Account</button>
        </p>
    </div>

    <p id="auth-message"></p>
</>
  <script src="https://cdn.jsdelivr.net/npm/@supabase/supabase-js@2"></script>
<script>
  const SUPABASE_URL = "https://kwznkfsxfehalefzgbxt.supabase.co";
  const SUPABASE_ANON_KEY = "sb_publishable_Cu6mwwaOfGixo51CzrCntw_qKruiou0";

  // Attach to window so any <script> block below can access it
  window.supabaseClient = window.supabase.createClient(SUPABASE_URL, SUPABASE_ANON_KEY);
  const supabaseClient = window.supabaseClient;
</script>

<div class="container">
    <h1>Mom's Household Ledger 📑</h1>
    <p class="subtitle">Context-Aware Current Account Tracker & Notebook</p>

    <!-- Main Section Tabs -->
    <div class="filter-bar" style="margin-bottom: 25px; grid-template-columns: 1fr 1fr;">
        <button class="filter-btn active" onclick="switchView('ledger', this)">💰 Transactions</button>
        <button class="filter-btn" onclick="switchView('notebook', this)">📝 Notebook & Shopping</button>
    </div>

    <!-- LEDGER VIEW -->
    <div id="ledger-view">
        <!-- Timeframe Filter Bar -->
        <div class="filter-bar">
            <button class="filter-btn active" onclick="setFilter('all', this)">All-Time</button>
            <button class="filter-btn" onclick="setFilter('daily', this)">Daily</button>
            <button class="filter-btn" onclick="setFilter('weekly', this)">Weekly</button>
            <button class="filter-btn" onclick="setFilter('monthly', this)">Monthly</button>
        </div>
        
        <!-- Scorecard Cards -->
        <div class="grid">
            <div class="card" style="margin-bottom: 0;">
                        <label for="note-date">Date for Note</label>
                <input type="date" id="note-date" required>
            </div>
            <button type="submit" class="btn" style="background-color: #ca8a04;">Save Note to Diary</button>
        </form>

        <!-- Historic Notes Log -->
        <div class="log-list">
            <h3 style="margin-top:0; color: #ca8a04;">Shopping Lists & Notes</h3>
            <div id="notes-container"></div>
          
    
    </div>
  

    <!-- System Backup Action Deck -->
    <div class="grid" style="margin-top: 20px; margin-bottom: 20px;">
        <button onclick="exportData()" class="btn" style="background-color: #475569; padding: 10px; font-size: 14px;">💾 Download Backup</button>
        <button onclick="document.getElementById('import-file').click()" class="btn" style="background-color: #0f172a; padding: 10px; font-size: 14px;">📂 Restore Backup</button>
        <input type="file" id="import-file" style="display:none;" onchange="importData(this)">
    </div>

</div>
  <script src="https://cdn.jsdelivr.net/npm/@supabase/supabase-js@2"></script>
<script>
let supabaseClient = null;
if (window.supabase) {
    supabaseClient = window.supabase.createClient(
        'kwznkfsxfehalefzgbxt',
        'sb_publishable_Cu6mwwaOfGixo51CzrCntw_qKruiou0'
    );
    console.log("Supabase client initialised!");
}
supabaseClient.auth.getSession().then(({ data, error }) => {
    if (error) {
        console.error("Supabase error:", error.message);
    } else {
        console.log("Supabase connection successful!");
        console.log("Current session:", data.session);
    }
});
<script src="https://cdn.jsdelivr.net/npm/@supabase/supabase-js@2/dist/umd/supabase.min.js"></script>
  
<script>
  
    let transactions = JSON.parse(localStorage.getItem('household_ledger_v2')) || [];
    let notes = JSON.parse(localStorage.getItem('household_notes_v2')) || [];
    let currentFilter = 'all';
  let searchTerm = '';
let editingTransactionId = null;
    const form = document.getElementById('ledger-form');
    const noteForm = document.getElementById('note-form');
    const logContainer = document.getElementById('log-container');
    const notesContainer = document.getElementById('notes-container');
    document.getElementById('transaction-search')
    .addEventListener('input', function() {
        searchTerm = this.value.trim().toLowerCase();
        updateApp();
    });
    const today = new Date();
    const localISODate = new Date(today.getTime() - (today.getTimezoneOffset() * 60000)).toISOString().split('T')[0];
    document.getElementById('custom-date').value = localISODate;
    document.getElementById('note-date').value = localISODate;

    function switchView(viewName, element) {
        const switchButtons = document.querySelectorAll('.container > .filter-bar .filter-btn');
        switchButtons.forEach(btn => btn.classList.remove('active'));
        element.classList.add('active');

        if (viewName === 'ledger') {
            document.getElementById('ledger-view').style.display = 'block';
            document.getElementById('notebook-view').style.display = 'none';
        } else {
            document.getElementById('ledger-view').style.display = 'none';
            document.getElementById('notebook-view').style.display = 'block';
        }
    }

    form.addEventListener('submit', (e) => {
        e.preventDefault();
        const newTx = {
            id: Date.now(),
            description: document.getElementById('description').value.trim(),
            type: document.getElementById('type').value,
            frequency: document.getElementById('frequency').value,
            amount: parseFloat(document.getElementById('amount').value),
            date: document.getElementById('custom-date').value
        };
        transactions.push(newTx);
        saveAndRender();
        form.reset();
        document.getElementById('custom-date').value = localISODate;
    });

    noteForm.addEventListener('submit', (e) => {
        e.preventDefault();
        const newNote = {
            id: Date.now(),
            content: document.getElementById('note-content').value.trim(),
            date: document.getElementById('note-date').value
        };
        notes.push(newNote);
        saveAndRender();
        noteForm.reset();
        document.getElementById('note-date').value = localISODate;
    });

    function deleteTransaction(id) {
        if (confirm('Delete this transaction?')) {
            transactions = transactions.filter(tx => tx.id !== id);
            saveAndRender();
        }
    }

    function deleteNote(id) {
        if (confirm('Delete this note?')) {
            notes = notes.filter(note => note.id !== id);
            saveAndRender();
        }
    }
function buyNoteItem(id) {
    const note = notes.find(n => n.id === id);
    if (!note) return;

    const costInput = prompt(`Enter amount spent for "${note.content}":`, "0.00");
    if (costInput === null) return;
    const amount = parseFloat(costInput);

    if (isNaN(amount) || amount <= 0) {
        alert("Please enter a valid amount.");
        return;
    }

    const newTx = {
        id: Date.now(),
        description: note.content,
        type: 'expense',
        frequency: 'one-time',
        amount: amount,
        date: localISODate
    };

    transactions.push(newTx);
    notes = notes.filter(n => n.id !== id);
    saveAndRender();
}

    function editNote(id) { 
        const note = notes.find(n => n.id === id);
        if (!note) return;

        const updatedContent = prompt("Edit your note or shopping list:", note.content);
        if (updatedContent !== null && updatedContent.trim() !== "") {
            note.content = updatedContent.trim();
            saveAndRender();
          
        }
    }

    function saveAndRender() {
        localStorage.setItem('household_ledger_v2', JSON.stringify(transactions));
        localStorage.setItem('household_notes_v2', JSON.stringify(notes));
        updateApp();
    }

    function setFilter(filterType, element) {
        const filterButtons = document.querySelectorAll('#ledger-view > .filter-bar .filter-btn');
        filterButtons.forEach(btn => btn.classList.remove('active'));
        element.classList.add('active');
        currentFilter = filterType;
        updateApp();
    }

    function updateApp() {
        let totalEarnings = 0;
        let totalSpending = 0;
        logContainer.innerHTML = '';
        notesContainer.innerHTML = '';

        const now = new Date();
        const contextMap = { 'all': 'Total', 'daily': 'Daily', 'weekly': 'Weekly', 'monthly': 'Monthly' };
        document.getElementById('earnings-label').innerText = `${contextMap[currentFilter]} Earnings`;
        document.getElementById('spending-label').innerText = `${contextMap[currentFilter]} Spending`;
        document.getElementById('log-heading').innerText = `Showing ${contextMap[currentFilter]} Records`;
function editTransaction(id) {
    const tx = transactions.find(item => item.id === id);
    if (!tx) return;

    editingTransactionId = id;

    document.getElementById('description').value = tx.description;
    document.getElementById('type').value = tx.type;
    document.getElementById('amount').value = tx.amount;
    document.getElementById('custom-date').value = tx.date;
    document.getElementById('frequency').value = tx.frequency || 'daily';

    document.querySelector('#ledger-form button[type="submit"]').textContent = 'Update Transaction';

    document.getElementById('ledger-form').scrollIntoView({
        behavior: 'smooth',
        block: 'center'
    });
}
            }
        }
    });

    if (error) {
        authMessage.textContent = error.message;
        return;
    }

    authMessage.textContent = data.session
        ? 'Account created. Please sign in.'
        : 'Account created! Check your email to confirm your account.';
});

document.getElementById('login-form').addEventListener('submit', async (e) => {
    e.preventDefault();

    const email = document.getElementById('login-email').value.trim();
    const password = document.getElementById('login-password').value;

    authMessage.textContent = 'Signing in...';

    const { error } = await supabaseClient.auth.signInWithPassword({
        email,
        password
    });

    if (error) {
        authMessage.textContent = error.message;
        return;
    }

    authMessage.textContent =
        'Signed in successfully! Your private dashboard is being prepared.';
});
updateApp();
  

</script> 

</body>
</html>
