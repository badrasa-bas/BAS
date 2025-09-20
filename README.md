<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>BAS - Mock Interview Platform</title>
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/fullcalendar/5.11.3/main.min.css">
    <style>
        /* Global Styles */
        :root {
            --primary: #2563eb;
            --secondary: #0f172a;
            --accent: #f59e0b;
            --light: #f8fafc;
            --gray: #64748b;
            --dark: #1e293b;
            --admin-primary: #7c3aed;
            --interviewer-primary: #059669;
            --candidate-primary: #2563eb;
        }
        
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
        }
        
        body {
            color: var(--dark);
            line-height: 1.6;
            background-color: var(--light);
            transition: all 0.3s ease;
        }
        
        body.rtl {
            direction: rtl;
            text-align: right;
        }
        
        .container {
            width: 90%;
            max-width: 1200px;
            margin: 0 auto;
            padding: 0 15px;
        }
        
        .btn {
            display: inline-block;
            padding: 12px 28px;
            background-color: var(--primary);
            color: white;
            border-radius: 4px;
            text-decoration: none;
            font-weight: 600;
            transition: all 0.3s ease;
            border: none;
            cursor: pointer;
        }
        
        .btn:hover {
            opacity: 0.9;
            transform: translateY(-2px);
        }
        
        .btn-outline {
            background-color: transparent;
            border: 2px solid var(--primary);
            color: var(--primary);
        }
        
        .btn-outline:hover {
            background-color: var(--primary);
            color: white;
        }
        
        .section-title {
            text-align: center;
            margin-bottom: 50px;
        }
        
        .section-title h2 {
            font-size: 2.5rem;
            color: var(--secondary);
            margin-bottom: 15px;
        }
        
        .section-title p {
            color: var(--gray);
            font-size: 1.1rem;
            max-width: 700px;
            margin: 0 auto;
        }
        
        section {
            padding: 80px 0;
        }
        
        /* Language Switcher */
        .language-switcher {
            position: fixed;
            top: 100px;
            right: 20px;
            z-index: 1000;
            background: white;
            border-radius: 50px;
            padding: 8px;
            box-shadow: 0 4px 12px rgba(0, 0, 0, 0.15);
            display: flex;
        }
        
        .lang-btn {
            width: 40px;
            height: 40px;
            border-radius: 50%;
            display: flex;
            align-items: center;
            justify-content: center;
            cursor: pointer;
            font-weight: bold;
            background: #f1f5f9;
            transition: all 0.3s ease;
        }
        
        .lang-btn.active {
            background: var(--primary);
            color: white;
        }
        
        /* Header Styles */
        header {
            background-color: white;
            box-shadow: 0 2px 10px rgba(0, 0, 0, 0.1);
            position: fixed;
            width: 100%;
            top: 0;
            z-index: 1000;
        }
        
        .header-container {
            display: flex;
            justify-content: space-between;
            align-items: center;
            padding: 20px 0;
        }
        
        .logo {
            display: flex;
            align-items: center;
            text-decoration: none;
        }
        
        .logo-text {
            font-size: 1.8rem;
            font-weight: 700;
            color: var(--primary);
        }
        
        .logo-text span {
            color: var(--accent);
        }
        
        nav ul {
            display: flex;
            list-style: none;
        }
        
        nav ul li {
            margin-left: 30px;
        }
        
        nav ul li a {
            text-decoration: none;
            color: var(--secondary);
            font-weight: 500;
            transition: color 0.3s ease;
        }
        
        nav ul li a:hover {
            color: var(--primary);
        }
        
        .user-type-selector {
            display: flex;
            background: #f1f5f9;
            border-radius: 50px;
            padding: 5px;
            margin-left: 20px;
        }
        
        .user-btn {
            padding: 8px 16px;
            border-radius: 50px;
            cursor: pointer;
            font-size: 0.9rem;
            font-weight: 500;
            transition: all 0.3s ease;
        }
        
        .user-btn.active {
            background: white;
            box-shadow: 0 2px 8px rgba(0, 0, 0, 0.1);
        }
        
        .candidate-btn.active {
            color: var(--candidate-primary);
        }
        
        .interviewer-btn.active {
            color: var(--interviewer-primary);
        }
        
        .admin-btn.active {
            color: var(--admin-primary);
        }
        
        .mobile-menu-btn {
            display: none;
            font-size: 1.5rem;
            background: none;
            border: none;
            color: var(--secondary);
            cursor: pointer;
        }
        
        /* Hero Section */
        .hero {
            padding: 160px 0 100px;
            background: linear-gradient(135deg, #f0f9ff 0%, #e0f2fe 100%);
        }
        
        .hero-content {
            display: flex;
            align-items: center;
            justify-content: space-between;
        }
        
        .hero-text {
            flex: 1;
            padding-right: 30px;
        }
        
        .hero-text h1 {
            font-size: 3.2rem;
            color: var(--secondary);
            margin-bottom: 20px;
            line-height: 1.2;
        }
        
        .hero-text p {
            font-size: 1.2rem;
            color: var(--gray);
            margin-bottom: 30px;
        }
        
        .hero-buttons {
            display: flex;
            gap: 15px;
        }
        
        .hero-image {
            flex: 1;
            text-align: center;
        }
        
        .hero-image img {
            max-width: 100%;
            border-radius: 10px;
            box-shadow: 0 20px 40px rgba(0, 0, 0, 0.1);
        }
        
        /* User Interface Sections */
        .interface-section {
            display: none;
            padding: 120px 0 60px;
        }
        
        .interface-section.active {
            display: block;
        }
        
        /* Candidate Dashboard */
        .dashboard {
            background: white;
            border-radius: 12px;
            box-shadow: 0 10px 25px rgba(0, 0, 0, 0.05);
            padding: 30px;
            margin-bottom: 40px;
        }
        
        .dashboard-header {
            display: flex;
            justify-content: space-between;
            align-items: center;
            margin-bottom: 30px;
        }
        
        .dashboard-title {
            font-size: 1.8rem;
            color: var(--secondary);
        }
        
        .stats-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
            gap: 20px;
            margin-bottom: 40px;
        }
        
        .stat-card {
            background: #f8fafc;
            border-radius: 10px;
            padding: 25px;
            text-align: center;
            border-left: 4px solid var(--candidate-primary);
        }
        
        .stat-card.interviewer {
            border-left-color: var(--interviewer-primary);
        }
        
        .stat-card.admin {
            border-left-color: var(--admin-primary);
        }
        
        .stat-number {
            font-size: 2.5rem;
            font-weight: 700;
            color: var(--secondary);
            margin-bottom: 10px;
        }
        
        .stat-label {
            color: var(--gray);
            font-size: 1rem;
        }
        
        /* Interviewer Availability */
        .availability-container {
            background: white;
            border-radius: 12px;
            box-shadow: 0 10px 25px rgba(0, 0, 0, 0.05);
            padding: 30px;
            margin-bottom: 40px;
        }
        
        .calendar-container {
            margin-bottom: 30px;
        }
        
        .time-slots {
            display: grid;
            grid-template-columns: repeat(auto-fill, minmax(150px, 1fr));
            gap: 15px;
            margin-top: 20px;
        }
        
        .time-slot {
            background: #f1f5f9;
            border: 1px solid #e2e8f0;
            border-radius: 8px;
            padding: 12px;
            text-align: center;
            cursor: pointer;
            transition: all 0.3s ease;
        }
        
        .time-slot:hover {
            background: #e0f2fe;
            border-color: var(--primary);
        }
        
        .time-slot.selected {
            background: var(--primary);
            color: white;
            border-color: var(--primary);
        }
        
        /* Booking Modal */
        .modal-overlay {
            position: fixed;
            top: 0;
            left: 0;
            right: 0;
            bottom: 0;
            background: rgba(0, 0, 0, 0.5);
            display: flex;
            align-items: center;
            justify-content: center;
            z-index: 2000;
            display: none;
        }
        
        .modal {
            background: white;
            border-radius: 12px;
            width: 90%;
            max-width: 600px;
            padding: 30px;
            box-shadow: 0 20px 40px rgba(0, 0, 0, 0.2);
        }
        
        .modal-header {
            display: flex;
            justify-content: space-between;
            align-items: center;
            margin-bottom: 20px;
        }
        
        .modal-title {
            font-size: 1.5rem;
            color: var(--secondary);
        }
        
        .close-modal {
            background: none;
            border: none;
            font-size: 1.5rem;
            cursor: pointer;
            color: var(--gray);
        }
        
        /* Admin Dashboard */
        .admin-dashboard {
            background: linear-gradient(135deg, #f5f3ff 0%, #ede9fe 100%);
            border: 1px solid #ddd6fe;
        }
        
        .admin-stats .stat-card {
            border-left-color: var(--admin-primary);
        }
        
        .data-table {
            width: 100%;
            border-collapse: collapse;
            margin-top: 20px;
        }
        
        .data-table th, .data-table td {
            padding: 12px 15px;
            text-align: left;
            border-bottom: 1px solid #e2e8f0;
        }
        
        .data-table th {
            background: #f1f5f9;
            font-weight: 600;
        }
        
        .data-table tr:hover {
            background: #f8fafc;
        }
        
        /* Admin Access Panel */
        .admin-access {
            position: fixed;
            bottom: 20px;
            left: 20px;
            z-index: 1000;
            background: white;
            border-radius: 8px;
            padding: 15px;
            box-shadow: 0 4px 12px rgba(0, 0, 0, 0.15);
            display: none;
        }
        
        .admin-access h3 {
            margin-bottom: 10px;
            color: var(--admin-primary);
        }
        
        .admin-toggle {
            position: fixed;
            bottom: 20px;
            left: 20px;
            z-index: 1000;
            width: 50px;
            height: 50px;
            border-radius: 50%;
            background: var(--admin-primary);
            color: white;
            display: flex;
            align-items: center;
            justify-content: center;
            cursor: pointer;
            box-shadow: 0 4px 12px rgba(0, 0, 0, 0.2);
        }
        
        /* Interviewer Selection */
        .interviewer-cards {
            display: grid;
            grid-template-columns: repeat(auto-fill, minmax(300px, 1fr));
            gap: 20px;
            margin: 30px 0;
        }
        
        .interviewer-card {
            background: white;
            border-radius: 10px;
            overflow: hidden;
            box-shadow: 0 5px 15px rgba(0, 0, 0, 0.1);
            transition: transform 0.3s ease;
        }
        
        .interviewer-card:hover {
            transform: translateY(-5px);
        }
        
        .interviewer-img {
            height: 200px;
            overflow: hidden;
        }
        
        .interviewer-img img {
            width: 100%;
            height: 100%;
            object-fit: cover;
        }
        
        .interviewer-info {
            padding: 20px;
        }
        
        .interviewer-name {
            font-size: 1.2rem;
            margin-bottom: 5px;
            color: var(--secondary);
        }
        
        .interviewer-sector {
            color: var(--primary);
            font-weight: 500;
            margin-bottom: 10px;
        }
        
        .interviewer-bio {
            color: var(--gray);
            margin-bottom: 15px;
            font-size: 0.9rem;
        }
        
        /* Responsive Styles */
        @media (max-width: 992px) {
            .hero-content {
                flex-direction: column;
                text-align: center;
            }
            
            .hero-text {
                padding-right: 0;
                margin-bottom: 40px;
            }
            
            .hero-buttons {
                justify-content: center;
            }
        }
        
        @media (max-width: 768px) {
            .mobile-menu-btn {
                display: block;
            }
            
            nav {
                position: fixed;
                top: 80px;
                left: -100%;
                width: 100%;
                height: calc(100vh - 80px);
                background-color: white;
                transition: left 0.3s ease;
                padding: 20px;
            }
            
            nav.active {
                left: 0;
            }
            
            nav ul {
                flex-direction: column;
            }
            
            nav ul li {
                margin: 15px 0;
            }
            
            .user-type-selector {
                margin-left: 0;
                margin-top: 20px;
                width: 100%;
            }
            
            .hero-text h1 {
                font-size: 2.5rem;
            }
            
            .section-title h2 {
                font-size: 2rem;
            }
            
            .language-switcher {
                top: auto;
                bottom: 20px;
                right: 20px;
            }
            
            .admin-toggle {
                bottom: 80px;
            }
        }
        
        /* RTL Specific Styles */
        body.rtl .header-container,
        body.rtl nav ul,
        body.rtl .hero-content,
        body.rtl .dashboard-header,
        body.rtl .modal-header {
            flex-direction: row-reverse;
        }
        
        body.rtl nav ul li {
            margin-left: 0;
            margin-right: 30px;
        }
        
        body.rtl .hero-text {
            padding-right: 0;
            padding-left: 30px;
        }
        
        body.rtl .user-type-selector {
            margin-left: 0;
            margin-right: 20px;
        }
        
        body.rtl .stat-card,
        body.rtl .time-slot,
        body.rtl .data-table th,
        body.rtl .data-table td {
            text-align: center;
        }
        
        body.rtl .data-table th, 
        body.rtl .data-table td {
            text-align: right;
        }
    </style>
</head>
<body>
    <!-- Language Switcher -->
    <div class="language-switcher">
        <div class="lang-btn active" id="lang-en">EN</div>
        <div class="lang-btn" id="lang-ar">AR</div>
    </div>

    <!-- Header -->
    <header>
        <div class="container header-container">
            <a href="#" class="logo">
                <div class="logo-text">BAS</div>
            </a>
            
            <nav>
                <ul>
                    <li><a href="#" class="nav-link" data-key="home">Home</a></li>
                    <li><a href="#" class="nav-link" data-key="services">Services</a></li>
                    <li><a href="#" class="nav-link" data-key="howItWorks">How It Works</a></li>
                    <li><a href="#" class="nav-link" data-key="about">About</a></li>
                    <li><a href="#" class="nav-link" data-key="contact">Contact</a></li>
                </ul>
                
                <div class="user-type-selector">
                    <div class="user-btn candidate-btn active" data-interface="candidate">Candidate</div>
                    <div class="user-btn interviewer-btn" data-interface="interviewer">Interviewer</div>
                    <div class="user-btn admin-btn" data-interface="admin" style="display: none;">Admin</div>
                </div>
            </nav>
            
            <button class="mobile-menu-btn">
                <i class="fas fa-bars"></i>
            </button>
        </div>
    </header>

    <!-- Public Homepage (Default) -->
    <section class="hero" id="home">
        <div class="container hero-content">
            <div class="hero-text">
                <h1 class="translate" data-key="heroTitle">Master Your Interview Skills with Expert Mock Sessions</h1>
                <p class="translate" data-key="heroText">BAS connects job seekers in KSA with experienced interviewers from consulting and banking sectors for realistic mock interviews that boost confidence and performance.</p>
                <div class="hero-buttons">
                    <a href="#" class="btn translate" data-key="bookNow">Book a Session</a>
                    <a href="#" class="btn btn-outline translate" data-key="learnHow">How It Works</a>
                </div>
            </div>
            <div class="hero-image">
                <img src="https://images.unsplash.com/photo-1586281380117-5a60ae2050cc?ixlib=rb-4.0.3&ixid=MnwxMjA3fDB8MHxwaG90by1wYWdlfHx8fGVufDB8fHx8&auto=format&fit=crop&w=800&q=80" alt="Mock Interview Session">
            </div>
        </div>
    </section>

    <!-- Candidate Interface -->
    <section class="interface-section" id="candidate-interface">
        <div class="container">
            <div class="dashboard">
                <div class="dashboard-header">
                    <h2 class="dashboard-title translate" data-key="candidateDashboard">Candidate Dashboard</h2>
                    <button class="btn translate" data-key="bookInterview" id="show-interviewers">Book New Interview</button>
                </div>
                
                <div class="stats-grid">
                    <div class="stat-card">
                        <div class="stat-number">3</div>
                        <div class="stat-label translate" data-key="upcomingInterviews">Upcoming Interviews</div>
                    </div>
                    <div class="stat-card">
                        <div class="stat-number">12</div>
                        <div class="stat-label translate" data-key="completedInterviews">Completed Interviews</div>
                    </div>
                    <div class="stat-card">
                        <div class="stat-number">4.7</div>
                        <div class="stat-label translate" data-key="avgRating">Average Rating</div>
                    </div>
                </div>
                
                <div id="interviewer-selection">
                    <h3 class="translate" data-key="selectInterviewer">Select an Interviewer</h3>
                    <p class="translate" data-key="selectInterviewerDesc">Choose from our expert interviewers in consulting and banking sectors.</p>
                    
                    <div class="interviewer-cards">
                        <div class="interviewer-card" data-interviewer="sarah">
                            <div class="interviewer-img">
                                <img src="https://images.unsplash.com/photo-1494790108377-be9c29b29330?ixlib=rb-4.0.3&ixid=MnwxMjA3fDB8MHxwaG90by1wYWdlfHx8fGVufDB8fHx8&auto=format&fit=crop&w=800&q=80" alt="Sarah Johnson">
                            </div>
                            <div class="interviewer-info">
                                <h4 class="interviewer-name">Sarah Johnson</h4>
                                <div class="interviewer-sector">Consulting Expert</div>
                                <p class="interviewer-bio">Former McKinsey consultant with 8+ years of experience in management consulting. Specialized in case interviews.</p>
                                <button class="btn btn-outline select-interviewer" data-interviewer="sarah">Select & View Availability</button>
                            </div>
                        </div>
                        
                        <div class="interviewer-card" data-interviewer="michael">
                            <div class="interviewer-img">
                                <img src="https://images.unsplash.com/photo-1472099645785-5658abf4ff4e?ixlib=rb-4.0.3&ixid=MnwxMjA3fDB8MHxwaG90by1wYWdlfHx8fGVufDB8fHx8&auto=format&fit=crop&w=800&q=80" alt="Michael Chen">
                            </div>
                            <div class="interviewer-info">
                                <h4 class="interviewer-name">Michael Chen</h4>
                                <div class="interviewer-sector">Banking Expert</div>
                                <p class="interviewer-bio">Investment banking professional with 10+ years at top-tier banks. Expert in technical banking interviews.</p>
                                <button class="btn btn-outline select-interviewer" data-interviewer="michael">Select & View Availability</button>
                            </div>
                        </div>
                    </div>
                </div>
                
                <div id="availability-view" style="display: none;">
                    <h3 class="translate" data-key="availableSlots">Available Time Slots</h3>
                    <p class="translate" data-key="selectSlot">Select from available interview slots below:</p>
                    
                    <div class="time-slots">
                        <div class="time-slot" data-time="2023-10-10T09:00">Mon, Oct 10 - 9:00 AM</div>
                        <div class="time-slot" data-time="2023-10-10T10:30">Mon, Oct 10 - 10:30 AM</div>
                        <div class="time-slot" data-time="2023-10-10T14:00">Mon, Oct 10 - 2:00 PM</div>
                        <div class="time-slot" data-time="2023-10-11T11:00">Tue, Oct 11 - 11:00 AM</div>
                        <div class="time-slot" data-time="2023-10-11T15:30">Tue, Oct 11 - 3:30 PM</div>
                        <div class="time-slot" data-time="2023-10-12T10:00">Wed, Oct 12 - 10:00 AM</div>
                        <div class="time-slot" data-time="2023-10-12T16:00">Wed, Oct 12 - 4:00 PM</div>
                        <div class="time-slot" data-time="2023-10-13T09:30">Thu, Oct 13 - 9:30 AM</div>
                    </div>
                    
                    <button class="btn" id="back-to-interviewers" style="margin-top: 20px;">Back to Interviewers</button>
                </div>
            </div>
        </div>
    </section>

    <!-- Interviewer Interface -->
    <section class="interface-section" id="interviewer-interface">
        <div class="container">
            <div class="dashboard">
                <div class="dashboard-header">
                    <h2 class="dashboard-title translate" data-key="interviewerDashboard">Interviewer Dashboard</h2>
                    <button class="btn translate" data-key="setAvailability">Set Availability</button>
                </div>
                
                <div class="stats-grid">
                    <div class="stat-card interviewer">
                        <div class="stat-number">5</div>
                        <div class="stat-label translate" data-key="scheduledInterviews">Scheduled Interviews</div>
                    </div>
                    <div class="stat-card interviewer">
                        <div class="stat-number">28</div>
                        <div class="stat-label translate" data-key="totalInterviews">Total Interviews Conducted</div>
                    </div>
                    <div class="stat-card interviewer">
                        <div class="stat-number">4.8</div>
                        <div class="stat-label translate" data-key="yourRating">Your Rating</div>
                    </div>
                </div>
                
                <div class="availability-container">
                    <h3 class="translate" data-key="yourAvailability">Your Availability</h3>
                    <p class="translate" data-key="availabilityInstructions">Set your available time slots for the next month. Candidates will be able to book from these slots.</p>
                    
                    <div class="calendar-container">
                        <div id="availability-calendar"></div>
                    </div>
                    
                    <h4 style="margin: 20px 0 10px;" class="translate" data-key="selectTimeSlots">Select Available Time Slots for: <span id="selected-date">October 10, 2023</span></h4>
                    
                    <div class="time-slots">
                        <div class="time-slot">9:00 AM</div>
                        <div class="time-slot">10:30 AM</div>
                        <div class="time-slot selected">12:00 PM</div>
                        <div class="time-slot">2:00 PM</div>
                        <div class="time-slot">3:30 PM</div>
                        <div class="time-slot">5:00 PM</div>
                    </div>
                    
                    <button class="btn" style="margin-top: 20px;" data-key="saveAvailability">Save Availability</button>
                </div>
            </div>
        </div>
    </section>

    <!-- Admin Interface -->
    <section class="interface-section" id="admin-interface">
        <div class="container">
            <div class="dashboard admin-dashboard">
                <div class="dashboard-header">
                    <h2 class="dashboard-title translate" data-key="adminDashboard">Admin Dashboard</h2>
                    <button class="btn translate" data-key="exportData">Export Data</button>
                </div>
                
                <div class="stats-grid admin-stats">
                    <div class="stat-card admin">
                        <div class="stat-number">42</div>
                        <div class="stat-label translate" data-key="totalBookings">Total Bookings</div>
                    </div>
                    <div class="stat-card admin">
                        <div class="stat-number">18</div>
                        <div class="stat-label translate" data-key="activeInterviewers">Active Interviewers</div>
                    </div>
                    <div class="stat-card admin">
                        <div class="stat-number">SAR 6,300</div>
                        <div class="stat-label translate" data-key="revenue">Revenue</div>
                    </div>
                </div>
                
                <h3 class="translate" data-key="recentBookings">Recent Bookings</h3>
                
                <table class="data-table">
                    <thead>
                        <tr>
                            <th class="translate" data-key="bookingId">Booking ID</th>
                            <th class="translate" data-key="candidateName">Candidate</th>
                            <th class="translate" data-key="interviewerName">Interviewer</th>
                            <th class="translate" data-key="sector">Sector</th>
                            <th class="translate" data-key="dateTime">Date & Time</th>
                            <th class="translate" data-key="status">Status</th>
                        </tr>
                    </thead>
                    <tbody>
                        <tr>
                            <td>#BK0012</td>
                            <td>Ahmed Al-Saud</td>
                            <td>Sarah Johnson</td>
                            <td>Consulting</td>
                            <td>Oct 15, 2023 - 10:00 AM</td>
                            <td>Confirmed</td>
                        </tr>
                        <tr>
                            <td>#BK0011</td>
                            <td>Fatima Rahman</td>
                            <td>Michael Chen</td>
                            <td>Banking</td>
                            <td>Oct 14, 2023 - 2:30 PM</td>
                            <td>Completed</td>
                        </tr>
                        <tr>
                            <td>#BK0010</td>
                            <td>Khalid Hassan</td>
                            <td>Emily Williams</td>
                            <td>Consulting</td>
                            <td>Oct 13, 2023 - 11:00 AM</td>
                            <td>Completed</td>
                        </tr>
                    </tbody>
                </table>
            </div>
        </div>
    </section>

    <!-- Booking Modal -->
    <div class="modal-overlay" id="booking-modal">
        <div class="modal">
            <div class="modal-header">
                <h3 class="modal-title translate" data-key="confirmBooking">Confirm Booking</h3>
                <button class="close-modal">&times;</button>
            </div>
            <div class="modal-body">
                <p class="translate" data-key="bookingDetails">You are booking a mock interview session with <strong>Sarah Johnson</strong> (Consulting) on <strong>Monday, October 10 at 9:00 AM</strong>.</p>
                
                <div class="form-group" style="margin-top: 20px;">
                    <label class="translate" data-key="uploadCV">Upload your CV (optional)</label>
                    <input type="file" accept=".pdf,.doc,.docx">
                </div>
                
                <div class="form-group">
                    <label class="translate" data-key="specialRequests">Special requests or notes</label>
                    <textarea placeholder="Any specific areas you want to focus on?"></textarea>
                </div>
                
                <button class="btn" style="width: 100%; margin-top: 20px;" data-key="confirmAndPay">Confirm & Pay (SAR 149)</button>
            </div>
        </div>
    </div>

    <!-- Admin Access Toggle -->
    <div class="admin-toggle" id="admin-toggle">
        <i class="fas fa-lock"></i>
    </div>
    
    <div class="admin-access" id="admin-access">
        <h3>Admin Access</h3>
        <p>Enter password to enable admin mode:</p>
        <input type="password" id="admin-password" placeholder="Admin password" style="padding: 8px; width: 100%; margin: 10px 0; border: 1px solid #ddd; border-radius: 4px;">
        <button class="btn" id="enable-admin" style="width: 100%;">Enable Admin</button>
    </div>

    <script src="https://cdnjs.cloudflare.com/ajax/libs/fullcalendar/5.11.3/main.min.js"></script>
    <script>
        document.addEventListener('DOMContentLoaded', function() {
            // Language switching functionality
            const langEn = document.getElementById('lang-en');
            const langAr = document.getElementById('lang-ar');
            const body = document.body;
            
            // Translation dictionary
            const translations = {
                'en': {
                    'home': 'Home',
                    'services': 'Services',
                    'howItWorks': 'How It Works',
                    'about': 'About',
                    'contact': 'Contact',
                    'heroTitle': 'Master Your Interview Skills with Expert Mock Sessions',
                    'heroText': 'BAS connects job seekers in KSA with experienced interviewers from consulting and banking sectors for realistic mock interviews that boost confidence and performance.',
                    'bookNow': 'Book a Session',
                    'learnHow': 'How It Works',
                    'candidateDashboard': 'Candidate Dashboard',
                    'bookInterview': 'Book New Interview',
                    'upcomingInterviews': 'Upcoming Interviews',
                    'completedInterviews': 'Completed Interviews',
                    'avgRating': 'Average Rating',
                    'selectInterviewer': 'Select an Interviewer',
                    'selectInterviewerDesc': 'Choose from our expert interviewers in consulting and banking sectors.',
                    'availableSlots': 'Available Time Slots',
                    'selectSlot': 'Select from available interview slots below:',
                    'interviewerDashboard': 'Interviewer Dashboard',
                    'setAvailability': 'Set Availability',
                    'scheduledInterviews': 'Scheduled Interviews',
                    'totalInterviews': 'Total Interviews Conducted',
                    'yourRating': 'Your Rating',
                    'yourAvailability': 'Your Availability',
                    'availabilityInstructions': 'Set your available time slots for the next month. Candidates will be able to book from these slots.',
                    'selectTimeSlots': 'Select Available Time Slots for:',
                    'saveAvailability': 'Save Availability',
                    'adminDashboard': 'Admin Dashboard',
                    'exportData': 'Export Data',
                    'totalBookings': 'Total Bookings',
                    'activeInterviewers': 'Active Interviewers',
                    'revenue': 'Revenue',
                    'recentBookings': 'Recent Bookings',
                    'bookingId': 'Booking ID',
                    'candidateName': 'Candidate',
                    'interviewerName': 'Interviewer',
                    'sector': 'Sector',
                    'dateTime': 'Date & Time',
                    'status': 'Status',
                    'confirmBooking': 'Confirm Booking',
                    'bookingDetails': 'You are booking a mock interview session with <strong>Sarah Johnson</strong> (Consulting) on <strong>Monday, October 10 at 9:00 AM</strong>.',
                    'uploadCV': 'Upload your CV (optional)',
                    'specialRequests': 'Special requests or notes',
                    'confirmAndPay': 'Confirm & Pay (SAR 149)'
                },
                'ar': {
                    'home': 'الرئيسية',
                    'services': 'الخدمات',
                    'howItWorks': 'كيف تعمل',
                    'about': 'عننا',
                    'contact': 'اتصل بنا',
                    'heroTitle': 'أتقن مهارات المقابلة مع جلسات محاكاة من قبل خبراء',
                    'heroText': 'يوفر BAS منصة تربط بين الباحثين عن عمل في المملكة العربية السعودية والمختصين في قطاعي الاستشارات والمصارف لإجراء مقابلات محاكاة واقعية تعزز الثقة والأداء.',
                    'bookNow': 'احجز جلستك',
                    'learnHow': 'كيف تعمل',
                    'candidateDashboard': 'لوحة تحكم المرشح',
                    'bookInterview': 'حجز مقابلة جديدة',
                    'upcomingInterviews': 'المقابلات القادمة',
                    'completedInterviews': 'المقابلات المكتملة',
                    'avgRating': 'متوسط التقييم',
                    'selectInterviewer': 'اختر المحاور',
                    'selectInterviewerDesc': 'اختر من بين محاورينا الخبراء في قطاعي الاستشارات والمصارف.',
                    'availableSlots': 'المواعيد المتاحة',
                    'selectSlot': 'اختر من المواعيد المتاحة للمقابلات أدناه:',
                    'interviewerDashboard': 'لوحة تحكم المحاور',
                    'setAvailability': 'تعيين المواعيد المتاحة',
                    'scheduledInterviews': 'المقابلات المجدولة',
                    'totalInterviews': 'إجمالي المقابلات التي أجريتها',
                    'yourRating': 'تقييمك',
                    'yourAvailability': 'مواعيدك المتاحة',
                    'availabilityInstructions': 'حدد المواعيد المتاحة لديك للشهر القادم. سيكون المرشحون قادرين على الحجز من هذه المواعيد.',
                    'selectTimeSlots': 'اختر المواعيد المتاحة ليوم:',
                    'saveAvailability': 'حفظ المواعيد',
                    'adminDashboard': 'لوحة تحكم المشرف',
                    'exportData': 'تصدير البيانات',
                    'totalBookings': 'إجمالي الحجوزات',
                    'activeInterviewers': 'المحاورون النشطون',
                    'revenue': 'الإيرادات',
                    'recentBookings': 'الحجوزات الحديثة',
                    'bookingId': 'رقم الحجز',
                    'candidateName': 'المرشح',
                    'interviewerName': 'المحاور',
                    'sector': 'القطاع',
                    'dateTime': 'التاريخ والوقت',
                    'status': 'الحالة',
                    'confirmBooking': 'تأكيد الحجز',
                    'bookingDetails': 'أنت تحجز جلسة مقابلة محاكاة مع <strong>سارة جونسون</strong> (استشارات) يوم <strong>الاثنين، 10 أكتوبر الساعة 9:00 صباحاً</strong>.',
                    'uploadCV': 'ارفع سيرتك الذاتية (اختياري)',
                    'specialRequests': 'طلبات خاصة أو ملاحظات',
                    'confirmAndPay': 'تأكيد الدفع (149 ريال)'
                }
            };
            
            langEn.addEventListener('click', function() {
                langEn.classList.add('active');
                langAr.classList.remove('active');
                body.classList.remove('rtl');
                changeLanguage('en');
            });
            
            langAr.addEventListener('click', function() {
                langAr.classList.add('active');
                langEn.classList.remove('active');
                body.classList.add('rtl');
                changeLanguage('ar');
            });
            
            function changeLanguage(lang) {
                document.querySelectorAll('.translate').forEach(element => {
                    const key = element.getAttribute('data-key');
                    if (translations[lang][key]) {
                        if (element.hasAttribute('placeholder')) {
                            element.setAttribute('placeholder', translations[lang][key]);
                        } else {
                            element.innerHTML = translations[lang][key];
                        }
                    }
                });
            }
            
            // User interface switching
            const userButtons = document.querySelectorAll('.user-btn');
            const interfaceSections = document.querySelectorAll('.interface-section');
            const heroSection = document.getElementById('home');
            const adminBtn = document.querySelector('.admin-btn');
            
            userButtons.forEach(button => {
                button.addEventListener('click', function() {
                    const interfaceType = this.getAttribute('data-interface');
                    
                    // Update active button
                    userButtons.forEach(btn => btn.classList.remove('active'));
                    this.classList.add('active');
                    
                    // Show the selected interface, hide others
                    interfaceSections.forEach(section => {
                        section.classList.remove('active');
                    });
                    
                    if (interfaceType === 'candidate') {
                        document.getElementById('candidate-interface').classList.add('active');
                        heroSection.style.display = 'block';
                    } else if (interfaceType === 'interviewer') {
                        document.getElementById('interviewer-interface').classList.add('active');
                        heroSection.style.display = 'none';
                    } else if (interfaceType === 'admin') {
                        document.getElementById('admin-interface').classList.add('active');
                        heroSection.style.display = 'none';
                    }
                });
            });
            
            // Initialize calendar for interviewer availability
            const calendarEl = document.getElementById('availability-calendar');
            const calendar = new FullCalendar.Calendar(calendarEl, {
                initialView: 'dayGridMonth',
                headerToolbar: {
                    left: 'prev,next today',
                    center: 'title',
                    right: 'dayGridMonth,timeGridWeek,timeGridDay'
                },
                height: 'auto',
                events: [
                    {
                        title: 'Available',
                        start: '2023-10-10',
                        color: '#059669'
                    },
                    {
                        title: 'Available',
                        start: '2023-10-11',
                        color: '#059669'
                    },
                    {
                        title: 'Available',
                        start: '2023-10-12',
                        color: '#059669'
                    },
                    {
                        title: 'Available',
                        start: '2023-10-13',
                        color: '#059669'
                    },
                    {
                        title: 'Busy',
                        start: '2023-10-14',
                        color: '#dc2626'
                    }
                ],
                dateClick: function(info) {
                    document.getElementById('selected-date').textContent = info.dateStr;
                }
            });
            calendar.render();
            
            // Time slot selection
            const timeSlots = document.querySelectorAll('.time-slot');
            timeSlots.forEach(slot => {
                slot.addEventListener('click', function() {
                    this.classList.toggle('selected');
                });
            });
            
            // Interviewer selection for candidates
            const showInterviewersBtn = document.getElementById('show-interviewers');
            const interviewerSelection = document.getElementById('interviewer-selection');
            const availabilityView = document.getElementById('availability-view');
            const backToInterviewersBtn = document.getElementById('back-to-interviewers');
            const selectInterviewerBtns = document.querySelectorAll('.select-interviewer');
            
            showInterviewersBtn.addEventListener('click', function() {
                interviewerSelection.style.display = 'block';
                availabilityView.style.display = 'none';
            });
            
            backToInterviewersBtn.addEventListener('click', function() {
                interviewerSelection.style.display = 'block';
                availabilityView.style.display = 'none';
            });
            
            selectInterviewerBtns.forEach(btn => {
                btn.addEventListener('click', function() {
                    const interviewer = this.getAttribute('data-interviewer');
                    interviewerSelection.style.display = 'none';
                    availabilityView.style.display = 'block';
                    
                    // In a real app, we would fetch the interviewer's availability from the server
                });
            });
            
            // Booking modal
            const bookingModal = document.getElementById('booking-modal');
            const closeModalBtn = document.querySelector('.close-modal');
            
            // Show booking modal when a time slot is selected
            availabilityView.querySelectorAll('.time-slot').forEach(slot => {
                slot.addEventListener('click', function() {
                    if (this.classList.contains('selected')) {
                        bookingModal.style.display = 'flex';
                    }
                });
            });
            
            closeModalBtn.addEventListener('click', function() {
                bookingModal.style.display = 'none';
            });
            
            // Admin access functionality
            const adminToggle = document.getElementById('admin-toggle');
            const adminAccess = document.getElementById('admin-access');
            const enableAdminBtn = document.getElementById('enable-admin');
            const adminPassword = document.getElementById('admin-password');
            
            adminToggle.addEventListener('click', function() {
                adminAccess.style.display = adminAccess.style.display === 'block' ? 'none' : 'block';
            });
            
            enableAdminBtn.addEventListener('click', function() {
                // In a real app, this would verify the password with the server
                if (adminPassword.value === 'admin123') {
                    adminBtn.style.display = 'block';
                    adminAccess.style.display = 'none';
                    alert('Admin mode enabled. You can now switch to the admin interface.');
                } else {
                    alert('Incorrect password. Please try again.');
                }
            });
            
            // Mobile menu toggle
            const mobileMenuBtn = document.querySelector('.mobile-menu-btn');
            const nav = document.querySelector('nav');
            
            mobileMenuBtn.addEventListener('click', function() {
                nav.classList.toggle('active');
            });
        });
    </script>
</body>
</html>
