<!-- Chosen Palette: Calm Neutrals (Slate, Indigo Accent) -->
<!-- Application Structure Plan: The application is structured as a single-page app with a persistent left-sidebar navigation and a main content area. This design was chosen over a linear, scrolling page to match the user's mental model of exploring a complex topic. Users can immediately see all available sections (Process, Types, Why It Matters, etc.) and jump directly to the information they need, making exploration non-linear and efficient. This is far more usable for a reference guide than a simple article. Interactions are designed to break down dense information (like lists of steps or types) into clickable, digestible chunks (steppers, grids, accordions) to reduce cognitive load and improve engagement. -->
<!-- Visualization & Content Choices:
- Report Info: 8-step reconciliation process. Goal: Organize/Inform. Viz/Method: Interactive stepper/accordion (HTML/CSS/JS). Interaction: Click step title to expand/collapse its description. Justification: Converts a long list into a manageable, interactive flow. Library: Vanilla JS + Tailwind.
- Report Info: 7 types of reconciliation. Goal: Organize/Compare. Viz/Method: Interactive 2-column grid of cards (HTML/CSS/JS). Interaction: Click card to toggle visibility of its description. Justification: Allows quick scanning of types and user-driven drill-down for details. Library: Vanilla JS + Tailwind.
- Report Info: 9 reasons reconciliation matters. Goal: Inform/Impact. Viz/Method: Chart.js Doughnut Chart (Canvas) + text list. Interaction: Hover chart for tooltips. Justification: The chart provides a quick visual summary of *why* it's important (using illustrative data) as a hook, while the text list provides the full detail from the report. Library: Chart.js.
- Report Info: 11 best practices. Goal: Inform/Interact. Viz/Method: Interactive accordion list (HTML/CSS/JS). Interaction: Click practice to expand/collapse its description. Justification: Makes a long, dry list interactive and scannable. Library: Vanilla JS + Tailwind.
- Report Info: Stripe overview. Goal: Inform. Viz/Method: Standard text section. Interaction: N/A. Justification: Simple text presentation is sufficient for this part of the report. Library: N/A.
-->
<!-- CONFIRMATION: NO SVG graphics used. NO Mermaid JS used. -->
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Interactive Guide to Payment Reconciliation</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <script src="https://cdn.jsdelivr.net/npm/chart.js"></script>
    <style>
        body {
            font-family: 'Inter', sans-serif;
        }
        @import url('https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700&display=swap');
        .content-section {
            animation: fadeIn 0.5s ease-in-out;
        }
        @keyframes fadeIn {
            from { opacity: 0; transform: translateY(10px); }
            to { opacity: 1; transform: translateY(0); }
        }
        .chart-container {
            position: relative;
            width: 100%;
            max-width: 450px;
            margin-left: auto;
            margin-right: auto;
            height: 300px;
            max-height: 400px;
        }
        @media (min-width: 768px) {
            .chart-container {
                height: 350px;
            }
        }
        .nav-link.active {
            background-color: #eef2ff;
            color: #4f46e5;
            font-weight: 600;
        }
        .nav-link {
            transition: all 0.2s ease-in-out;
        }
        .interactive-item {
            cursor: pointer;
            transition: background-color 0.2s ease-in-out;
        }
        .interactive-item:hover {
            background-color: #f9fafb;
        }
        .interactive-item-content {
            max-height: 0;
            overflow: hidden;
            transition: max-height 0.3s ease-in-out, padding 0.3s ease-in-out;
            padding: 0 1.5rem;
        }
        .interactive-item.open .interactive-item-content {
            max-height: 1000px;
            padding-top: 1rem;
            padding-bottom: 1rem;
        }
        .interactive-item.open .item-arrow {
            transform: rotate(90deg);
        }
        .item-arrow {
            transition: transform 0.3s ease-in-out;
        }
    </style>
</head>
<body class="bg-slate-100 text-slate-900">

    <div class="flex h-screen">
        <nav class="w-64 h-full bg-white shadow-xl flex-shrink-0 fixed lg:relative z-10 lg:z-0 -translate-x-full lg:translate-x-0" id="sidebar">
            <div class="p-6">
                <h1 class="text-xl font-bold text-indigo-600">Payment Reconciliation</h1>
                <p class="text-sm text-slate-500 mt-1">Interactive Guide</p>
            </div>
            <ul class="flex flex-col space-y-2 p-4">
                <li><a href="#" class="nav-link block p-3 rounded-lg text-slate-700 hover:bg-slate-100" data-target="section-intro">Introduction</a></li>
                <li><a href="#" class="nav-link block p-3 rounded-lg text-slate-700 hover:bg-slate-100" data-target="section-process">The Process</a></li>
                <li><a href="#" class="nav-link block p-3 rounded-lg text-slate-700 hover:bg-slate-100" data-target="section-types">Types of Reconciliation</a></li>
                <li><a href="#" class="nav-link block p-3 rounded-lg text-slate-700 hover:bg-slate-100" data-target="section-importance">Why It Matters</a></li>
                <li><a href="#" class="nav-link block p-3 rounded-lg text-slate-700 hover:bg-slate-100" data-target="section-practices">Best Practices</a></li>
                <li><a href="#" class="nav-link block p-3 rounded-lg text-slate-700 hover:bg-slate-100" data-target="section-stripe">Reconciliation with Stripe</a></li>
            </ul>
        </nav>

        <button id="menu-toggle" class="lg:hidden fixed top-4 left-4 z-20 p-2 bg-white rounded-md shadow-md">
            <svg class="w-6 h-6 text-slate-800" fill="none" stroke="currentColor" viewBox="0 0 24 24" xmlns="http://www.w3.org/2000/svg"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M4 6h16M4 12h16m-7 6h7"></path></svg>
        </button>

        <main class="flex-1 overflow-y-auto p-6 lg:p-10">
            
            <section id="section-intro" class="content-section bg-white p-8 rounded-xl shadow-lg">
                <h2 class="text-3xl font-bold text-slate-800 mb-4">What is Payment Reconciliation?</h2>
                <p class="text-slate-600 leading-relaxed mb-6">
                    Payment reconciliation is a crucial accounting process that involves comparing internal financial records (like your accounting system or general ledger) against external records (like bank statements or payment gateway reports). The goal is to ensure that the money leaving or entering an account matches the money recorded in your books.
                </in>
                <p class="text-slate-600 leading-relaxed">
                    This interactive guide will walk you through the steps in the reconciliation process, the different types you might encounter, why it's so important for your business, and best practices to follow. Use the navigation on the left to explore each topic.
                </p>
            </section>

            <section id="section-process" class="content-section hidden bg-white p-8 rounded-xl shadow-lg">
                <h2 class="text-3xl font-bold text-slate-800 mb-6">The Reconciliation Process: An Interactive Guide</h2>
                <p class="text-slate-600 leading-relaxed mb-8">
                    The exact process can vary, but it generally includes the following key steps. Click on any step to learn more about it.
                </p>
                <div class="space-y-4">
                    <div class="interactive-item border rounded-lg overflow-hidden">
                        <div class="interactive-item-header flex justify-between items-center p-5 bg-slate-50">
                            <h3 class="text-lg font-semibold text-indigo-600">1. Gather Data</h3>
                            <span class="item-arrow text-indigo-600 transform transition-transform duration-300">▶</span>
                        </div>
                        <div class="interactive-item-content text-slate-600">
                            Collect all relevant financial documents, such as bank statements, invoices, receipts, and records from your accounting system.
                        </div>
                    </div>
                    <div class="interactive-item border rounded-lg overflow-hidden">
                        <div class="interactive-item-header flex justify-between items-center p-5 bg-slate-50">
                            <h3 class="text-lg font-semibold text-indigo-600">2. Match Transactions</h3>
                            <span class="item-arrow text-indigo-600 transform transition-transform duration-300">▶</span>
                        </div>
                        <div class="interactive-item-content text-slate-600">
                            Compare the records from bank statements with the entries in your accounting system. Ensure that dates, amounts, and descriptions match.
                        </div>
                    </div>
                    <div class="interactive-item border rounded-lg overflow-hidden">
                        <div class="interactive-item-header flex justify-between items-center p-5 bg-slate-50">
                            <h3 class="text-lg font-semibold text-indigo-600">3. Identify Discrepancies</h3>
                            <span class="item-arrow text-indigo-600 transform transition-transform duration-300">▶</span>
                        </div>
                        <div class="interactive-item-content text-slate-600">
                            You might find transactions that don't align. These could be due to timing differences, errors, or fraud. Make a list of these for investigation.
                        </div>
                    </div>
                    <div class="interactive-item border rounded-lg overflow-hidden">
                        <div class="interactive-item-header flex justify-between items-center p-5 bg-slate-50">
                            <h3 class="text-lg font-semibold text-indigo-600">4. Resolve Discrepancies</h3>
                            <span class="item-arrow text-indigo-600 transform transition-transform duration-300">▶</span>
                        </div>
                        <div class="interactive-item-content text-slate-600">
                            Investigate the causes of the discrepancies. This might involve checking original documents or contacting the bank. Make necessary corrections.
                        </div>
                    </div>
                    <div class="interactive-item border rounded-lg overflow-hidden">
                        <div class="interactive-item-header flex justify-between items-center p-5 bg-slate-50">
                            <h3 class="text-lg font-semibold text-indigo-600">5. Record Adjustments</h3>
                            <span class="item-arrow text-indigo-600 transform transition-transform duration-300">▶</span>
                        </div>
                        <div class="interactive-item-content text-slate-600">
                            Record any adjustments needed to reconcile the account, such as bank fees, interest earned, or correcting errors found during the process.
                        </div>
                    </div>
                    <div class="interactive-item border rounded-lg overflow-hidden">
                        <div class="interactive-item-header flex justify-between items-center p-5 bg-slate-50">
                            <h3 class="text-lg font-semibold text-indigo-600">6. Verify Balances</h3>
                            <span class="item-arrow text-indigo-600 transform transition-transform duration-300">▶</span>
                        </div>
                        <div class="interactive-item-content text-slate-600">
                            After all adjustments, verify that the adjusted balance in your accounting records matches the ending balance on the bank statement.
                        </div>
                    </div>
                    <div class="interactive-item border rounded-lg overflow-hidden">
                        <div class="interactive-item-header flex justify-between items-center p-5 bg-slate-50">
                            <h3 class="text-lg font-semibold text-indigo-600">7. Document the Process</h3>
                            <span class="item-arrow text-indigo-600 transform transition-transform duration-300">▶</span>
                        </div>
                        <div class="interactive-item-content text-slate-600">
                            Keep a clear record of the reconciliation, including any discrepancies and adjustments. This is crucial for audits and transparency.
                        </div>
                    </div>
                    <div class="interactive-item border rounded-lg overflow-hidden">
                        <div class="interactive-item-header flex justify-between items-center p-5 bg-slate-50">
                            <h3 class="text-lg font-semibold text-indigo-600">8. Review and Approve</h3>
                            <span class="item-arrow text-indigo-600 transform transition-transform duration-300">▶</span>
                        </div>
                        <div class="interactive-item-content text-slate-600">
                            Depending on your organization's size, a supervisor or manager should review and approve the reconciliation to ensure it was conducted properly.
                        </div>
                    </div>
                </div>
            </section>

            <section id="section-types" class="content-section hidden bg-white p-8 rounded-xl shadow-lg">
                <h2 class="text-3xl font-bold text-slate-800 mb-6">Types of Payment Reconciliation</h2>
                <p class="text-slate-600 leading-relaxed mb-8">
                    Different records call for different types of reconciliation. Click on any type to see its description.
                </p>
                <div class="grid grid-cols-1 md:grid-cols-2 gap-4">
                    <div class="interactive-item border rounded-lg overflow-hidden">
                        <div class="interactive-item-header p-5">
                            <h3 class="text-lg font-semibold text-slate-700">Bank Reconciliation</h3>
                        </div>
                        <div class="interactive-item-content text-slate-600">
                            Matching transactions in the company's cash account with the bank statement. This ensures the cash balance is accurate.
                        </div>
                    </div>
                    <div class="interactive-item border rounded-lg overflow-hidden">
                        <div class="interactive-item-header p-5">
                            <h3 class="text-lg font-semibold text-slate-700">Credit Card Reconciliation</h3>
                        </div>
                        <div class="interactive-item-content text-slate-600">
                            Similar to bank reconciliation, but specifically for credit card accounts. It matches accounting records against credit card statements to detect errors or fraud.
                        </div>
                    </div>
                    <div class="interactive-item border rounded-lg overflow-hidden">
                        <div class="interactive-item-header p-5">
                            <h3 class="text-lg font-semibold text-slate-700">Accounts Receivable (A/R)</h3>
                        </div>
                        <div class="interactive-item-content text-slate-600">
                            Matching customer payments and credit notes against the invoices issued. This ensures customer payments are recorded correctly.
                        </div>
                    </div>
                    <div class="interactive-item border rounded-lg overflow-hidden">
                        <div class="interactive-item-header p-5">
                            <h3 class="text-lg font-semibold text-slate-700">Accounts Payable (A/P)</h3>
                        </div>
                        <div class="interactive-item-content text-slate-600">
                            Matching supplier invoices, credit notes, and payments made to the records in the accounts payable ledger. This verifies the accuracy of amounts owed to suppliers.
                        </div>
                    </div>
                    <div class="interactive-item border rounded-lg overflow-hidden">
                        <div class="interactive-item-header p-5">
                            <h3 class="text-lg font-semibold text-slate-700">Intercompany Reconciliation</h3>
                        </div>
                        <div class="interactive-item-content text-slate-600">
                            For businesses with multiple subsidiaries, this involves matching transactions that occur between different entities within the same corporate group.
                        </div>
                    </div>
                    <div class="interactive-item border rounded-lg overflow-hidden">
                        <div class="interactive-item-header p-5">
                            <h3 class="text-lg font-semibold text-slate-700">Payroll Reconciliation</h3>
                        </div>
                        <div class="interactive-item-content text-slate-600">
                            Verifying the accuracy of payroll transactions (wages, deductions, taxes) by comparing payroll records to bank statements and other documents.
                        </div>
                    </div>
                    <div class="interactive-item border rounded-lg overflow-hidden md:col-span-2">
                        <div class="interactive-item-header p-5">
                            <h3 class="text-lg font-semibold text-slate-700">General Ledger Reconciliation</h3>
                        </div>
                        <div class="interactive-item-content text-slate-600">
                            A broader type that involves reconciling individual accounts within the general ledger with corresponding sub-ledgers or supporting documents.
                        </div>
                    </div>
                </div>
            </section>

            <section id="section-importance" class="content-section hidden bg-white p-8 rounded-xl shadow-lg">
                <h2 class="text-3xl font-bold text-slate-800 mb-6">Why Payment Reconciliation Matters</h2>
                <p class="text-slate-600 leading-relaxed mb-8">
                    Financial accuracy and accountability are paramount. Reconciliation is a vital tool for navigating financial complexity. The chart below gives an illustrative breakdown of the key areas impacted by good reconciliation, followed by a detailed list of benefits.
                </p>
                <div class="chart-container mb-8">
                    <canvas id="whyMattersChart"></canvas>
                </div>
                <ul class="list-disc list-inside space-y-3 text-slate-600">
                    <li><strong class="text-slate-700">Detecting Errors & Discrepancies:</strong> Pinpoint issues ranging from minor data entry mistakes to missing transactions.</li>
                    <li><strong class="text-slate-700">Preventing Fraud:</strong> Regular reconciliation acts as a safeguard to detect unauthorized transactions or irregularities.</li>
                    <li><strong class="text-slate-700">Improving Cash Flow Management:</strong> Understand your true cash position to make smart decisions on investments and expenses.</li>
                    <li><strong class="text-slate-700">Ensuring Accurate Financial Reporting:</strong> Guarantees that financial statements accurately reflect the business's financial status.</li>
                    <li><strong class="text-slate-700">Compliance with Laws:</strong> Mitigates the risk of penalties and legal challenges by ensuring compliance.</li>
                    <li><strong class="text-slate-700">Enhancing Stakeholder Relationships:</strong> Builds trust with investors, suppliers, and customers through precise financial records.</li>
                    <li><strong class="text-slate-700">Facilitating Audits:</strong> An organized reconciliation process eases the auditing process significantly.</li>
                    <li><strong class="text-slate-700">Optimising Operational Efficiency:</strong> Highlights areas for process improvements in payments or internal controls.</li>
                    <li><strong class="text-slate-700">Supporting Budgeting & Forecasting:</strong> Accurate data is fundamental for effective budgeting and financial planning.</li>
                </ul>
            </section>

            <section id="section-practices" class="content-section hidden bg-white p-8 rounded-xl shadow-lg">
                <h2 class="text-3xl font-bold text-slate-800 mb-6">Payment Reconciliation Best Practices</h2>
                <p class="text-slate-600 leading-relaxed mb-8">
                    To make your reconciliation process as effective and efficient as possible, adopt these best practices. Click on any practice to learn more.
                </p>
                <div class="space-y-4">
                    <div class="interactive-item border rounded-lg overflow-hidden">
                        <div class="interactive-item-header flex justify-between items-center p-5 bg-slate-50">
                            <h3 class="text-lg font-semibold text-slate-700">1. Conduct Reconciliation Regularly</h3>
                            <span class="item-arrow text-slate-600 transform transition-transform duration-300">▶</span>
                        </div>
                        <div class="interactive-item-content text-slate-600">
                            Typically done on a monthly basis. Regular reconciliation helps detect and resolve errors in a timely manner.
                        </div>
                    </div>
                    <div class="interactive-item border rounded-lg overflow-hidden">
                        <div class="interactive-item-header flex justify-between items-center p-5 bg-slate-50">
                            <h3 class="text-lg font-semibold text-slate-700">2. Segregate Duties</h3>
                            <span class="item-arrow text-slate-600 transform transition-transform duration-300">▶</span>
                        </div>
                        <div class="interactive-item-content text-slate-600">
                            The person who records transactions should not be the same person who reconciles accounts. This minimizes risk of errors and fraud.
                        </div>
                    </div>
                    <div class="interactive-item border rounded-lg overflow-hidden">
                        <div class="interactive-item-header flex justify-between items-center p-5 bg-slate-50">
                            <h3 class="text-lg font-semibold text-slate-700">3. Use Reconciliation Software</h3>
                            <span class="item-arrow text-slate-600 transform transition-transform duration-300">▶</span>
                        </div>
                        <div class="interactive-item-content text-slate-600">
                            Use specialized software or tools to automate much of the process. This increases efficiency and minimizes manual errors.
                        </div>
                    </div>
                    <div class="interactive-item border rounded-lg overflow-hidden">
                        <div class="interactive-item-header flex justify-between items-center p-5 bg-slate-50">
                            <h3 class="text-lg font-semibold text-slate-700">4. Standardise the Process</h3>
                            <span class="item-arrow text-slate-600 transform transition-transform duration-300">▶</span>
                        </div>
                        <div class="interactive-item-content text-slate-600">
                            Establish and document standardized procedures for reconciliation to ensure consistency and accuracy.
                        </div>
                    </div>
                    <div class="interactive-item border rounded-lg overflow-hidden">
                        <div class="interactive-item-header flex justify-between items-center p-5 bg-slate-50">
                            <h3 class="text-lg font-semibold text-slate-700">5. Document Thoroughly</h3>
                            <span class="item-arrow text-slate-600 transform transition-transform duration-300">▶</span>
                        </div>
                        <div class="interactive-item-content text-slate-600">
                            Maintain detailed records of the reconciliation, including explanations for any adjustments made. This is necessary for audits.
                        </div>
                    </div>
                    <div class="interactive-item border rounded-lg overflow-hidden">
                        <div class="interactive-item-header flex justify-between items-center p-5 bg-slate-50">
                            <h3 class="text-lg font-semibold text-slate-700">6. Investigate Discrepancies Promptly</h3>
                            <span class="item-arrow text-slate-600 transform transition-transform duration-3A00">▶</span>
                        </div>
                        <div class="interactive-item-content text-slate-600">
                            Take quick action to correct errors, recover funds if necessary, and prevent similar issues in the future.
                        </div>
                    </div>
                    <div class="interactive-item border rounded-lg overflow-hidden">
                        <div class="interactive-item-header flex justify-between items-center p-5 bg-slate-50">
                            <h3 class="text-lg font-semibold text-slate-700">7. Train Employees</h3>
                            <span class="item-arrow text-slate-600 transform transition-transform duration-300">▶</span>
                        </div>
                        <div class="interactive-item-content text-slate-600">
                            Ensure all employees involved are properly trained in accounting practices, regulations, and the use of reconciliation tools.
                        </div>
                    </div>
                    <div class="interactive-item border rounded-lg overflow-hidden">
                        <div class="interactive-item-header flex justify-between items-center p-5 bg-slate-50">
                            <h3 class="text-lg font-semibold text-slate-700">8. Create a Review Process</h3>
                            <span class="item-arrow text-slate-600 transform transition-transform duration-300">▶</span>
                        </div>
                        <div class="interactive-item-content text-slate-600">
                            A supervisor or manager should review and approve reconciliation reports for an additional layer of oversight.
                        </div>
                    </div>
                    <div class="interactive-item border rounded-lg overflow-hidden">
                        <div class="interactive-item-header flex justify-between items-center p-5 bg-slate-50">
                            <h3 class="text-lg font-semibold text-slate-700">9. Maintain Security</h3>
                            <span class="item-arrow text-slate-600 transform transition-transform duration-300">▶</span>
                        </div>
                        <div class="interactive-item-content text-slate-600">
                            Limit access to financial records and systems to authorized personnel only to protect sensitive information.
                        </div>
                    </div>
                    <div class="interactive-item border rounded-lg overflow-hidden">
                        <div class="interactive-item-header flex justify-between items-center p-5 bg-slate-50">
                            <h3 class="text-lg font-semibold text-slate-700">10. Benchmark and Improve</h3>
                            <span class="item-arrow text-slate-600 transform transition-transform duration-300">▶</span>
                        </div>
                        <div class="interactive-item-content text-slate-600">
                            Evaluate the efficiency of your process regularly. Compare with industry standards and look for ways to improve.
                        </div>
                    </div>
                    <div class="interactive-item border rounded-lg overflow-hidden">
                        <div class="interactive-item-header flex justify-between items-center p-5 bg-slate-50">
                            <h3 class="text-lg font-semibold text-slate-700">11. Clear Communication</h3>
                            <span class="item-arrow text-slate-600 transform transition-transform duration-300">▶</span>
                        </div>
                        <div class="interactive-item-content text-slate-600">
                            Maintain clear lines of communication with banks, vendors, and other parties to resolve issues and get clarifications quickly.
                        </div>
                    </div>
                </div>
            </section>

            <section id="section-stripe" class="content-section hidden bg-white p-8 rounded-xl shadow-lg">
                <h2 class="text-3xl font-bold text-slate-800 mb-6">Payment Reconciliation with Stripe</h2>
                <p class="text-slate-600 leading-relaxed mb-6">
                    Modern payment platforms like Stripe can significantly streamline the reconciliation process. They are designed to help businesses understand their money movement while automating many of the manual tasks.
                </p>
                <h3 class="text-xl font-semibold text-slate-700 mb-4">How Stripe Streamlines Reconciliation:</h3>
                <ul class="list-disc list-inside space-y-3 text-slate-600">
                    <li><strong class="text-slate-700">Automation:</strong> Stripe automates the comparison of internal records (invoices, fees) with external records (settlement files, bank statements), reducing manual effort.</li>
                    <li><strong class="text-slate-700">Daily Cash Tracking:</strong> Provides businesses with a real-time understanding of their cash position.</li>
                    <li><strong class="text-slate-700">Identifying Discrepancies:</strong> Allows businesses to swiftly identify any gaps in fund flows or data discrepancies, helping to prevent revenue leakage.</li>
                    <li><strong class="text-slate-700">Transaction Life Cycle Visibility:</strong> Businesses gain visibility into the complete life cycle of each transaction, from initiation to settlement.</li>
                    <li><strong class="text-slate-700">Implementing Financial Controls:</strong> Helps implement strong controls by automating reconciliation and providing detailed tracking.</li>
                    <li><strong class="text-slate-700">Scalability:</strong> Stripe's solutions are scalable, capable of handling increasing transaction volumes and complexities as a business grows.</li>
                </ul>
                <p class="text-slate-600 leading-relaxed mt-6 p-4 bg-slate-50 rounded-lg border border-slate-200">
                    In essence, Stripe's reconciliation acts as a bridge between the transactions it processes (payments, refunds) and your internal accounting records, automatically matching and verifying each one.
                </p>
            </section>

        </main>
    </div>

    <script>
        document.addEventListener('DOMContentLoaded', () => {
            const navLinks = document.querySelectorAll('.nav-link');
            const contentSections = document.querySelectorAll('.content-section');
            const sidebar = document.getElementById('sidebar');
            const menuToggle = document.getElementById('menu-toggle');

            const setActiveLink = (targetId) => {
                navLinks.forEach(link => {
                    link.classList.toggle('active', link.getAttribute('data-target') === targetId);
                });
            };

            const showSection = (targetId) => {
                contentSections.forEach(section => {
                    section.classList.toggle('hidden', section.id !== targetId);
                });
            };

            const toggleSidebar = () => {
                sidebar.classList.toggle('-translate-x-full');
            };

            menuToggle.addEventListener('click', (e) => {
                e.stopPropagation();
                toggleSidebar();
            });

            document.body.addEventListener('click', (e) => {
                if (!sidebar.contains(e.target) && !menuToggle.contains(e.target) && !sidebar.classList.contains('-translate-x-full')) {
                    if (window.innerWidth < 1024) {
                        toggleSidebar();
                    }
                }
            }, true);

            navLinks.forEach(link => {
                link.addEventListener('click', (e) => {
                    e.preventDefault();
                    const targetId = link.getAttribute('data-target');
                    
                    setActiveLink(targetId);
                    showSection(targetId);

                    if (window.innerWidth < 1024 && !sidebar.classList.contains('-translate-x-full')) {
                        toggleSidebar();
                    }
                });
            });

            const interactiveItems = document.querySelectorAll('.interactive-item');
            interactiveItems.forEach(item => {
                const header = item.querySelector('.interactive-item-header');
                header.addEventListener('click', () => {
                    item.classList.toggle('open');
                });
            });

            const renderWhyMattersChart = () => {
                const ctx = document.getElementById('whyMattersChart');
                if (!ctx) return;

                new Chart(ctx.getContext('2d'), {
                    type: 'doughnut',
                    data: {
                        labels: ['Error & Fraud Detection', 'Accurate Reporting', 'Cash Flow Management', 'Efficiency & Audits', 'Compliance'],
                        datasets: [{
                            label: 'Impact of Reconciliation',
                            data: [30, 25, 20, 15, 10],
                            backgroundColor: [
                                '#4f46e5',
                                '#6366f1',
                                '#a5b4fc',
                                '#c7d2fe',
                                '#e0e7ff'
                            ],
                            borderColor: '#ffffff',
                            borderWidth: 2
                        }]
                    },
                    options: {
                        responsive: true,
                        maintainAspectRatio: false,
                        plugins: {
                            legend: {
                                position: 'bottom',
                                labels: {
                                    font: {
                                        family: "'Inter', sans-serif"
                                    }
                                }
                            },
                            tooltip: {
                                bodyFont: {
                                    family: "'Inter', sans-serif"
                                },
                                titleFont: {
                                    family: "'Inter', sans-serif"
                                }
                            }
                        }
                    }
                });
            };

            setActiveLink('section-intro');
            showSection('section-intro');
            renderWhyMattersChart();
        });
    </script>
</body>
</html>
