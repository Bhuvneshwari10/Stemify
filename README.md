<!DOCTYPE html>
<html lang="en">
 <head>
  <meta charset="utf-8"/>
  <meta content="width=device-width, initial-scale=1.0" name="viewport"/>
  <title>
   STEMify - Simplifying STEM Education
  </title>
  <style>
   * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            font-family: 'Arial', sans-serif;
            background: linear-gradient(90deg, #4facfe 0%, #00f2fe 100%);
            min-height: 100vh;
            color: #333;
        }

        .container {
            max-width: 1200px;
            margin: 0 auto;
            padding: 20px;
        }

        .header {
            text-align: center;
            color: white;
            margin-bottom: 30px;
        }

        .logo {
            font-size: 3rem;
            font-weight: bold;
            margin-bottom: 10px;
        }

        .tagline {
            font-size: 1.2rem;
            opacity: 0.9;
        }

        .login-container {
            background: white;
            border-radius: 15px;
            padding: 40px;
            box-shadow: 0 10px 30px rgba(0,0,0,0.3);
            max-width: 400px;
            margin: 0 auto;
        }

        .login-tabs {
            display: flex;
            margin-bottom: 30px;
            border-radius: 10px;
            overflow: hidden;
            background: #f0f0f0;
        }

        .login-tab {
            flex: 1;
            padding: 15px;
            text-align: center;
            cursor: pointer;
            transition: all 0.3s;
            border: none;
            background: transparent;
            font-size: 14px;
            font-weight: 600;
        }

        .login-tab.active {
            background: #667eea;
            color: white;
        }

        .login-form {
            display: none;
        }

        .login-form.active {
            display: block;
        }

        .form-group {
            margin-bottom: 20px;
        }

        .form-group label {
            display: block;
            margin-bottom: 5px;
            font-weight: 600;
            color: #555;
        }

        .form-group input {
            width: 100%;
            padding: 12px;
            border: 2px solid #ddd;
            border-radius: 8px;
            font-size: 16px;
            transition: border-color 0.3s;
        }

        .form-group input:focus {
            outline: none;
            border-color: #667eea;
        }

        .login-btn {
            width: 100%;
            padding: 12px;
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            color: white;
            border: none;
            border-radius: 8px;
            font-size: 16px;
            font-weight: 600;
            cursor: pointer;
            transition: transform 0.3s;
        }

        .login-btn:hover {
            transform: translateY(-2px);
        }

        .dashboard {
            display: none;
            background: white;
            border-radius: 15px;
            min-height: 80vh;
        }

        .dashboard.active {
            display: block;
        }

        .dashboard-header {
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            color: white;
            padding: 20px;
            border-radius: 15px 15px 0 0;
            display: flex;
            justify-content: space-between;
            align-items: center;
        }

        .user-info {
            display: flex;
            align-items: center;
            gap: 15px;
        }

        .avatar {
            width: 50px;
            height: 50px;
            border-radius: 50%;
            background: #fff;
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 24px;
        }

        .logout-btn {
            background: rgba(255,255,255,0.2);
            color: white;
            border: 1px solid white;
            padding: 8px 16px;
            border-radius: 5px;
            cursor: pointer;
            transition: background 0.3s;
        }

        .logout-btn:hover {
            background: rgba(255,255,255,0.3);
        }

        .dashboard-content {
            padding: 30px;
        }

        .dashboard-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
            gap: 20px;
            margin-top: 20px;
        }

        .dashboard-card {
            background: linear-gradient(135deg, #f5f7fa 0%, #c3cfe2 100%);
            border-radius: 10px;
            padding: 20px;
            text-align: center;
            cursor: pointer;
            transition: all 0.3s;
            box-shadow: 0 4px 15px rgba(0,0,0,0.1);
        }

        .dashboard-card:hover {
            transform: translateY(-5px);
            box-shadow: 0 8px 25px rgba(0,0,0,0.15);
        }

        .card-icon {
            font-size: 3rem;
            margin-bottom: 15px;
        }

        .card-title {
            font-size: 1.2rem;
            font-weight: 600;
            margin-bottom: 10px;
        }

        .card-description {
            color: #666;
            font-size: 0.9rem;
        }

        .chatbot {
            position: fixed;
            bottom: 20px;
            right: 20px;
            width: 60px;
            height: 60px;
            background: #667eea;
            border-radius: 50%;
            display: flex;
            align-items: center;
            justify-content: center;
            color: white;
            font-size: 24px;
            cursor: pointer;
            box-shadow: 0 4px 15px rgba(0,0,0,0.2);
            transition: all 0.3s;
            z-index: 1000;
        }

        .chatbot:hover {
            transform: scale(1.1);
        }

        .modal {
            display: none;
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            background: rgba(0,0,0,0.5);
            z-index: 1001;
        }

        .modal-content {
            background: white;
            margin: 10% auto;
            padding: 20px;
            border-radius: 15px;
            max-width: 500px;
            max-height: 70vh;
            overflow-y: auto;
        }

        .modal-header {
            display: flex;
            justify-content: space-between;
            align-items: center;
            margin-bottom: 20px;
            padding-bottom: 10px;
            border-bottom: 2px solid #eee;
        }

        .close {
            font-size: 28px;
            cursor: pointer;
            color: #aaa;
        }

        .close:hover {
            color: #000;
        }

        .subject-grid, .puzzle-grid, .career-grid, .classmate-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(150px, 1fr));
            gap: 15px;
            margin-top: 20px;
        }

        .subject-item, .puzzle-item, .career-item, .classmate-item {
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            color: white;
            padding: 20px;
            border-radius: 10px;
            text-align: center;
            cursor: pointer;
            transition: transform 0.3s;
        }

        .subject-item:hover, .puzzle-item:hover, .career-item:hover, .classmate-item:hover {
            transform: scale(1.05);
        }

        .progress-bar {
            background: #e0e0e0;
            border-radius: 10px;
            height: 20px;
            margin: 10px 0;
        }

        .progress-fill {
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            height: 100%;
            border-radius: 10px;
            transition: width 0.5s;
        }

        .stats-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
            gap: 20px;
            margin: 20px 0;
        }

        .stat-card {
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            color: white;
            padding: 20px;
            border-radius: 10px;
            text-align: center;
        }

        .stat-number {
            font-size: 2rem;
            font-weight: bold;
            margin-bottom: 10px;
        }

        .leaderboard-item {
            display: flex;
            justify-content: space-between;
            align-items: center;
            padding: 15px;
            margin-bottom: 10px;
            background: linear-gradient(135deg, #f5f7fa 0%, #c3cfe2 100%);
            border-radius: 10px;
        }

        .rank {
            font-size: 1.5rem;
            font-weight: bold;
            color: #667eea;
            margin-right: 15px;
        }

        .teacher-tools {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
            gap: 20px;
            margin-top: 20px;
        }

        .tool-section {
            background: #f8f9fa;
            padding: 20px;
            border-radius: 10px;
            border-left: 4px solid #667eea;
        }

        .class-selector {
            margin-bottom: 20px;
        }

        .class-selector select {
            padding: 10px;
            border: 2px solid #ddd;
            border-radius: 5px;
            font-size: 16px;
            background: white;
        }

        .upload-area {
            border: 2px dashed #667eea;
            padding: 30px;
            text-align: center;
            border-radius: 10px;
            margin-top: 15px;
            cursor: pointer;
            transition: background 0.3s;
        }

        .upload-area:hover {
            background: rgba(102, 126, 234, 0.1);
        }

        .welcome-message {
            text-align: center;
            margin-bottom: 30px;
        }

        .welcome-title {
            font-size: 2.5rem;
            color: #667eea;
            margin-bottom: 15px;
        }

        .points-display {
            background: linear-gradient(135deg, #ffd700 0%, #ffed4e 100%);
            color: #333;
            padding: 15px;
            border-radius: 10px;
            margin: 20px 0;
            text-align: center;
            font-weight: bold;
        }

        @media (max-width: 768px) {
            .container {
                padding: 10px;
            }
            
            .login-container {
                padding: 20px;
            }
            
            .dashboard-grid {
                grid-template-columns: 1fr;
            }
            
            .logo {
                font-size: 2rem;
            }
        }

        /* Offline indicator */
        .offline-indicator {
            position: fixed;
            top: 0;
            left: 0;
            right: 0;
            background: #f44336;
            color: white;
            text-align: center;
            padding: 10px;
            display: none;
            z-index: 1002;
        }

        .offline-indicator.show {
            display: block;
        }
  </style>
 </head>
 <body>
    <header style="display: flex; justify-content: space-between; align-items: center; padding: 12px 20px; background: linear-gradient(90deg, #4facfe 0%, #00f2fe 100%); color: white; font-family: 'Arial', sans-serif; box-shadow: 0px 2px 5px rgba(0,0,0,0.2);">
        <!-- Left side: App Title -->
        <h1 style="margin: 0; font-size: 22px; font-weight: bold;">🎓 STEMify</h1>

        <!-- Right side: Language & Profile -->
        <div style="display: flex; align-items: center; gap: 15px;">
            <!-- Language Dropdown -->
            <select id="languageSelect" style="padding: 6px 10px; font-size: 14px; border-radius: 5px; border: none; outline: none; cursor: pointer;">
                <option value="en" selected>English</option>
                <option value="hi">हिन्दी</option>
                <option value="od">ଓଡ଼ିଆ</option>
                <option value="be">বাংলা</option>
                <option value="gu">ગુજરાતી</option>
                <option value="mr">मराठी</option>
                <option value="te">తెలుగు</option>
                <option value="be">বাংলা</option>
            </select>

            <!-- Profile Icon -->
            <img src="https://cdn-icons-png.flaticon.com/512/847/847969.png" 
                alt="Profile" 
                style="width: 35px; height: 35px; border-radius: 50%; cursor: pointer; border: 2px solid white;">
        </div>
    </header>
  <div class="offline-indicator" id="offlineIndicator">
   📡 You're offline. Some features may not work properly.
  </div>
  <div class="container">
   <!-- Header -->
   <div class="header">
    <div class="logo">
     🎓 STEMify
    </div>
    <div class="tagline">
     Simplifying STEM Education
    </div>
   </div>
   <!-- Login Container -->
   <div class="login-container" id="loginContainer">
    <div class="login-tabs">
     <button class="login-tab active" onclick="switchTab('student')">
      👨‍🎓 Student
     </button>
     <button class="login-tab" onclick="switchTab('teacher')">
      👩‍🏫 Teacher
     </button>
     <button class="login-tab" onclick="switchTab('parent')">
      👨‍👩‍👧‍👦 Parent
     </button>
    </div>
    <form class="login-form active" id="studentLogin">
     <div class="form-group">
      <label>
       Student ID
      </label>
      <input placeholder="Enter your student ID" required="" type="text"/>
     </div>
     <div class="form-group">
      <label>
       Password
      </label>
      <input placeholder="Enter your password" required="" type="password"/>
     </div>
     <button class="login-btn" type="submit">
      Login as Student
     </button>
    </form>
    <form class="login-form" id="teacherLogin">
     <div class="form-group">
      <label>
       Teacher ID
      </label>
      <input placeholder="Enter your teacher ID" required="" type="text"/>
     </div>
     <div class="form-group">
      <label>
       Password
      </label>
      <input placeholder="Enter your password" required="" type="password"/>
     </div>
     <button class="login-btn" type="submit">
      Login as Teacher
     </button>
    </form>
    <form class="login-form" id="parentLogin">
     <div class="form-group">
      <label>
       Parent ID
      </label>
      <input placeholder="Enter your parent ID" required="" type="text"/>
     </div>
     <div class="form-group">
      <label>
       Password
      </label>
      <input placeholder="Enter your password" required="" type="password"/>
     </div>
     <button class="login-btn" type="submit">
      Login as Parent
     </button>
    </form>
   </div>
   <!-- Student Dashboard -->
   <div class="dashboard" id="studentDashboard">
    <div class="dashboard-header">
     <div class="user-info">
      <div class="avatar">
       👨‍🎓
      </div>
      <div>
       <div style="font-size: 1.2rem; font-weight: bold;">
        Welcome, Rahul!
       </div>
       <div style="opacity: 0.8;">
        Class 10 - Science Stream
       </div>
      </div>
     </div>
     <button class="logout-btn" onclick="logout()">
      Logout
     </button>
    </div>
    <div class="dashboard-content">
     <div class="welcome-message">
      <div class="welcome-title">
       Ready to Learn? 🚀
      </div>
      <div class="points-display">
       🏆 Your Points:
       <span id="studentPoints">
        1,250
       </span>
       | Level:
       <span id="studentLevel">
        Gold
       </span>
      </div>
     </div>
     <div class="dashboard-grid">
      <div class="dashboard-card" onclick="openModal('quizModal')">
       <div class="card-icon">
        📝
       </div>
       <div class="card-title">
        Tests &amp; Quizzes
       </div>
       <div class="card-description">
        Practice and test your knowledge
       </div>
      </div>
      <div class="dashboard-card" onclick="openModal('puzzleModal')">
       <div class="card-icon">
        🧩
       </div>
       <div class="card-title">
        Puzzles
       </div>
       <div class="card-description">
        Brain teasers and logical puzzles
       </div>
      </div>
      <div class="dashboard-card" onclick="openModal('storyModal')">
       <div class="card-icon">
        📚
       </div>
       <div class="card-title">
        Storytelling
       </div>
       <div class="card-description">
        Learn through interactive stories
       </div>
      </div>
      <div class="dashboard-card" onclick="openModal('materialModal')">
       <div class="card-icon">
        📖
       </div>
       <div class="card-title">
        Learning Material
       </div>
       <div class="card-description">
        Study resources and content
       </div>
      </div>
      <div class="dashboard-card" onclick="openModal('careerModal')">
       <div class="card-icon">
        💼
       </div>
       <div class="card-title">
        Career Options
       </div>
       <div class="card-description">
        Explore future career paths
       </div>
      </div>
      <div class="dashboard-card" onclick="openModal('badgeModal')">
       <div class="card-icon">
        🏅
       </div>
       <div class="card-title">
        Badges
       </div>
       <div class="card-description">
        Your achievements and rewards
       </div>
      </div>
      <div class="dashboard-card" onclick="openModal('leaderboardModal')">
       <div class="card-icon">
        🏆
       </div>
       <div class="card-title">
        Leaderboard
       </div>
       <div class="card-description">
        See how you rank among peers
       </div>
      </div>
      <div class="dashboard-card" onclick="openModal('progressModal')">
       <div class="card-icon">
        📊
       </div>
       <div class="card-title">
        Progress Report
       </div>
       <div class="card-description">
        Track your learning journey
       </div>
      </div>
      <div class="dashboard-card" onclick="openModal('classmateModal')">
       <div class="card-icon">
        👥
       </div>
       <div class="card-title">
        Fellow Classmates
       </div>
       <div class="card-description">
        Connect with your classmates
       </div>
      </div>
      <div class="dashboard-card" onclick="openModal('entranceModal')">
       <div class="card-icon">
        🎯
       </div>
       <div class="card-title">
        Entrance Prep
       </div>
       <div class="card-description">
        JEE, NEET, CAT, CA preparation
       </div>
      </div>
     </div>
    </div>
   </div>
   <!-- Teacher Dashboard -->
   <div class="dashboard" id="teacherDashboard">
    <div class="dashboard-header">
     <div class="user-info">
      <div class="avatar">
       👩‍🏫
      </div>
      <div>
       <div style="font-size: 1.2rem; font-weight: bold;">
        Welcome, Mrs. Sharma!
       </div>
       <div style="opacity: 0.8;">
        Mathematics Teacher
       </div>
      </div>
     </div>
     <button class="logout-btn" onclick="logout()">
      Logout
     </button>
    </div>
    <div class="dashboard-content">
     <div class="class-selector">
      <label>
       Select Class:
      </label>
      <select onchange="switchClass(this.value)">
       <option value="10A">
        Class 10-A
       </option>
       <option value="10B">
        Class 10-B
       </option>
       <option value="11A">
        Class 11-A
       </option>
       <option value="12A">
        Class 12-A
       </option>
      </select>
     </div>
     <div class="teacher-tools">
      <div class="tool-section">
       <h3>
        📝 Attendance
       </h3>
       <button class="login-btn" onclick="openModal('attendanceModal')">
        Take Attendance
       </button>
      </div>
      <div class="tool-section">
       <h3>
        📹 Upload Videos
       </h3>
       <div class="upload-area" onclick="document.getElementById('videoUpload').click()">
        <div>
         📹 Click to upload video lessons
        </div>
        <input accept="video/*" id="videoUpload" style="display: none;" type="file"/>
       </div>
      </div>
      <div class="tool-section">
       <h3>
        📚 Upload Study Material
       </h3>
       <div class="upload-area" onclick="document.getElementById('materialUpload').click()">
        <div>
         📄 Click to upload study materials
        </div>
        <input accept=".pdf,.doc,.docx,.ppt,.pptx" id="materialUpload" style="display: none;" type="file"/>
       </div>
      </div>
      <div class="tool-section">
       <h3>
        📝 Create Test
       </h3>
       <button class="login-btn" onclick="openModal('createTestModal')">
        Schedule Online Test
       </button>
      </div>
      <div class="tool-section">
       <h3>
        📊 Student Progress
       </h3>
       <button class="login-btn" onclick="openModal('teacherProgressModal')">
        View Progress Reports
       </button>
      </div>
      <div class="tool-section">
       <h3>
        🏆 Class Leaderboard
       </h3>
       <button class="login-btn" onclick="openModal('teacherLeaderboardModal')">
        View Leaderboard
       </button>
      </div>
     </div>
    </div>
   </div>
   <!-- Parent Dashboard -->
   <div class="dashboard" id="parentDashboard">
    <div class="dashboard-header">
     <div class="user-info">
      <div class="avatar">
       👨‍👩‍👧‍👦
      </div>
      <div>
       <div style="font-size: 1.2rem; font-weight: bold;">
        Welcome, Mr. Gupta!
       </div>
       <div style="opacity: 0.8;">
        Parent of Rahul Gupta
       </div>
      </div>
     </div>
     <button class="logout-btn" onclick="logout()">
      Logout
     </button>
    </div>
    <div class="dashboard-content">
     <div class="welcome-message">
      <div class="welcome-title">
       Your Child's Progress 👶
      </div>
     </div>
     <div class="stats-grid">
      <div class="stat-card">
       <div class="stat-number">
        4.2
       </div>
       <div>
        Hours/Day Average
       </div>
      </div>
      <div class="stat-card">
       <div class="stat-number">
        85%
       </div>
       <div>
        Overall Performance
       </div>
      </div>
      <div class="stat-card">
       <div class="stat-number">
        12
       </div>
       <div>
        Badges Earned
       </div>
      </div>
      <div class="stat-card">
       <div class="stat-number">
        1,250
       </div>
       <div>
        Points Scored
       </div>
      </div>
     </div>
     <div class="dashboard-grid">
      <div class="dashboard-card" onclick="openModal('parentProgressModal')">
       <div class="card-icon">
        📈
       </div>
       <div class="card-title">
        Progress Report
       </div>
       <div class="card-description">
        View detailed progress analysis
       </div>
      </div>
      <div class="dashboard-card" onclick="openModal('timeSpentModal')">
       <div class="card-icon">
        ⏰
       </div>
       <div class="card-title">
        Time Tracking
       </div>
       <div class="card-description">
        Monitor study time and activity
       </div>
      </div>
      <div class="dashboard-card" onclick="openModal('marksModal')">
       <div class="card-icon">
        📊
       </div>
       <div class="card-title">
        Test Scores
       </div>
       <div class="card-description">
        View test results and marks
       </div>
      </div>
      <div class="dashboard-card" onclick="openModal('parentBadgeModal')">
       <div class="card-icon">
        🏆
       </div>
       <div class="card-title">
        Achievements
       </div>
       <div class="card-description">
        Badges and accomplishments
       </div>
      </div>
     </div>
    </div>
   </div>
  </div>
  <!-- Chatbot -->
  <div class="chatbot" onclick="openModal('chatbotModal')">
   🤖
  </div>
  <!-- Modals (I'll include key modals due to space constraints) -->
  <!-- Quiz Modal -->
  <div class="modal" id="quizModal">
   <div class="modal-content">
    <div class="modal-header">
     <h2>
      📝 Tests &amp; Quizzes
     </h2>
     <span class="close" onclick="closeModal('quizModal')">
      ×
     </span>
    </div>
    <div class="subject-grid">
     <div class="subject-item">
      📊 Mathematics
     </div>
     <div class="subject-item">
      🔬 Physics
     </div>
     <div class="subject-item">
      🧪 Chemistry
     </div>
     <div class="subject-item">
      🌱 Biology
     </div>
     <div class="subject-item">
      🌍 Geography
     </div>
     <div class="subject-item">
      📚 English
     </div>
     <div class="subject-item">
      🏛️ History
     </div>
     <div class="subject-item">
      💻 Computer Science
     </div>
    </div>
   </div>
  </div>
  <!-- Puzzle Modal -->
  <div class="modal" id="puzzleModal">
   <div class="modal-content">
    <div class="modal-header">
     <h2>
      🧩 Puzzles
     </h2>
     <span class="close" onclick="closeModal('puzzleModal')">
      ×
     </span>
    </div>
    <div class="puzzle-grid">
     <div class="puzzle-item">
      🔢 Number Logic
     </div>
     <div class="puzzle-item">
      🧠 Brain Teasers
     </div>
     <div class="puzzle-item">
      🔤 Word Puzzles
     </div>
     <div class="puzzle-item">
      🔍 Pattern Recognition
     </div>
     <div class="puzzle-item">
      ⚡ Quick Math
     </div>
    </div>
   </div>
  </div>
  <!-- Career Modal -->
  <div class="modal" id="careerModal">
   <div class="modal-content">
    <div class="modal-header">
     <h2>
      💼 Career Options
     </h2>
     <span class="close" onclick="closeModal('careerModal')">
      ×
     </span>
    </div>
    <div class="career-grid">
     <div class="career-item">
      👨‍⚕️ Doctor
     </div>
     <div class="career-item">
      👨‍💻 Software Engineer
     </div>
     <div class="career-item">
      👨‍🔬 Scientist
     </div>
     <div class="career-item">
      👨‍🏫 Teacher
     </div>
     <div class="career-item">
      👨‍💼 Business Analyst
     </div>
     <div class="career-item">
      👨‍🎨 Designer
     </div>
    </div>
   </div>
  </div>
  <!-- Classmate Modal -->
  <div class="modal" id="classmateModal">
   <div class="modal-content">
    <div class="modal-header">
     <h2>
      👥 Fellow Classmates
     </h2>
     <span class="close" onclick="closeModal('classmateModal')">
      ×
     </span>
    </div>
    <div class="classmate-grid">
     <div class="classmate-item">
      👨‍🎓 Arjun Sharma
     </div>
     <div class="classmate-item">
      👩‍🎓 Priya Patel
     </div>
     <div class="classmate-item">
      👨‍🎓 Vikram Singh
     </div>
     <div class="classmate-item">
      👩‍🎓 Anjali Gupta
     </div>
     <div class="classmate-item">
      👨‍🎓 Rohit Kumar
     </div>
     <div class="classmate-item">
      👩‍🎓 Sneha Jain
     </div>
    </div>
   </div>
  </div>
  <!-- Entrance Exam Prep Modal -->
  <div class="modal" id="entranceModal">
   <div class="modal-content">
    <div class="modal-header">
     <h2>
      🎯 College Entrance Prep
     </h2>
     <span class="close" onclick="closeModal('entranceModal')">
      ×
     </span>
    </div>
    <div class="career-grid">
     <div class="career-item">
      🔬 JEE Preparation
     </div>
     <div class="career-item">
      ⚕️ NEET Preparation
     </div>
     <div class="career-item">
      💼 CAT Preparation
     </div>
     <div class="career-item">
      💰 CA Preparation
     </div>
    </div>
   </div>
  </div>
  <!-- Leaderboard Modal -->
  <div class="modal" id="leaderboardModal">
   <div class="modal-content">
    <div class="modal-header">
     <h2>
      🏆 Leaderboard
     </h2>
     <span class="close" onclick="closeModal('leaderboardModal')">
      ×
     </span>
    </div>
    <div class="leaderboard-item">
     <div style="display: flex; align-items: center;">
      <div class="rank">
       1
      </div>
      <div>
       🥇 Priya Patel
      </div>
     </div>
     <div>
      1,450 pts
     </div>
    </div>
    <div class="leaderboard-item">
     <div style="display: flex; align-items: center;">
      <div class="rank">
       2
      </div>
      <div>
       🥈 Rahul Gupta (You)
      </div>
     </div>
     <div>
      1,250 pts
     </div>
    </div>
    <div class="leaderboard-item">
     <div style="display: flex; align-items: center;">
      <div class="rank">
       3
      </div>
      <div>
       🥉 Arjun Sharma
      </div>
     </div>
     <div>
      1,180 pts
     </div>
    </div>
    <div class="leaderboard-item">
     <div style="display: flex; align-items: center;">
      <div class="rank">
       4
      </div>
      <div>
       👨‍🎓 Vikram Singh
      </div>
     </div>
     <div>
      1,050 pts
     </div>
    </div>
    <div class="leaderboard-item">
     <div style="display: flex; align-items: center;">
      <div class="rank">
       5
      </div>
      <div>
       👩‍🎓 Anjali Gupta
      </div>
     </div>
     <div>
      980 pts
     </div>
    </div>
   </div>
  </div>
  <!-- Progress Modal -->
  <div class="modal" id="progressModal">
   <div class="modal-content">
    <div class="modal-header">
     <h2>
      📊 Your Progress Report
     </h2>
     <span class="close" onclick="closeModal('progressModal')">
      ×
     </span>
    </div>
    <div style="margin: 20px 0;">
     <h4>
      Mathematics
     </h4>
     <div class="progress-bar">
      <div class="progress-fill" style="width: 85%;">
      </div>
     </div>
     <div>
      85% Complete
     </div>
    </div>
    <div style="margin: 20px 0;">
     <h4>
      Physics
     </h4>
     <div class="progress-bar">
      <div class="progress-fill" style="width: 78%;">
      </div>
     </div>
     <div>
      78% Complete
     </div>
    </div>
    <div style="margin: 20px 0;">
     <h4>
      Chemistry
     </h4>
     <div class="progress-bar">
      <div class="progress-fill" style="width: 92%;">
      </div>
     </div>
     <div>
      92% Complete
     </div>
    </div>
    <div style="margin: 20px 0;">
     <h4>
      Biology
     </h4>
     <div class="progress-bar">
      <div class="progress-fill" style="width: 68%;">
      </div>
     </div>
     <div>
      68% Complete
     </div>
    </div>
   </div>
  </div>
  <!-- Badge Modal -->
  <div class="modal" id="badgeModal">
   <div class="modal-content">
    <div class="modal-header">
     <h2>
      🏅 Your Badges
     </h2>
     <span class="close" onclick="closeModal('badgeModal')">
      ×
     </span>
    </div>
    <div class="dashboard-grid">
     <div class="dashboard-card" style="background: linear-gradient(135deg, #ffd700 0%, #ffed4e 100%);">
      <div class="card-icon">
       🥇
      </div>
      <div class="card-title">
       Math Master
      </div>
      <div class="card-description">
       Completed 50 math problems
      </div>
     </div>
     <div class="dashboard-card" style="background: linear-gradient(135deg, #c0c0c0 0%, #e8e8e8 100%);">
      <div class="card-icon">
       🥈
      </div>
      <div class="card-title">
       Quiz Champion
      </div>
      <div class="card-description">
       Scored 90%+ in 5 quizzes
      </div>
     </div>
     <div class="dashboard-card" style="background: linear-gradient(135deg, #cd7f32 0%, #deb887 100%);">
      <div class="card-icon">
       🥉
      </div>
      <div class="card-title">
       Science Explorer
      </div>
      <div class="card-description">
       Completed science module
      </div>
     </div>
     <div class="dashboard-card" style="background: linear-gradient(135deg, #9b59b6 0%, #c39bd3 100%);">
      <div class="card-icon">
       🌟
      </div>
      <div class="card-title">
       Weekly Star
      </div>
      <div class="card-description">
       Top performer this week
      </div>
     </div>
    </div>
   </div>
  </div>
  <!-- Storytelling Modal -->
  <div class="modal" id="storyModal">
   <div class="modal-content">
    <div class="modal-header">
     <h2>
      📚 Interactive Stories
     </h2>
     <span class="close" onclick="closeModal('storyModal')">
      ×
     </span>
    </div>
    <div class="dashboard-grid">
     <div class="dashboard-card">
      <div class="card-icon">
       🚀
      </div>
      <div class="card-title">
       Space Adventure
      </div>
      <div class="card-description">
       Learn physics through space exploration
      </div>
     </div>
     <div class="dashboard-card">
      <div class="card-icon">
       🌿
      </div>
      <div class="card-title">
       Nature's Secrets
      </div>
      <div class="card-description">
       Discover biology in the forest
      </div>
     </div>
     <div class="dashboard-card">
      <div class="card-icon">
       ⚗️
      </div>
      <div class="card-title">
       Chemistry Lab
      </div>
      <div class="card-description">
       Magical experiments and reactions
      </div>
     </div>
     <div class="dashboard-card">
      <div class="card-icon">
       🏛️
      </div>
      <div class="card-title">
       Time Machine
      </div>
      <div class="card-description">
       Journey through history
      </div>
     </div>
    </div>
   </div>
  </div>
  <!-- Learning Material Modal -->
  <div class="modal" id="materialModal">
   <div class="modal-content">
    <div class="modal-header">
     <h2>
      📖 Learning Materials
     </h2>
     <span class="close" onclick="closeModal('materialModal')">
      ×
     </span>
    </div>
    <div class="dashboard-grid">
     <div class="dashboard-card">
      <div class="card-icon">
       📹
      </div>
      <div class="card-title">
       Video Lessons
      </div>
      <div class="card-description">
       Interactive video content
      </div>
     </div>
     <div class="dashboard-card">
      <div class="card-icon">
       📄
      </div>
      <div class="card-title">
       Notes &amp; PDFs
      </div>
      <div class="card-description">
       Downloadable study materials
      </div>
     </div>
     <div class="dashboard-card">
      <div class="card-icon">
       🎧
      </div>
      <div class="card-title">
       Audio Lessons
      </div>
      <div class="card-description">
       Listen and learn on the go
      </div>
     </div>
     <div class="dashboard-card">
      <div class="card-icon">
       📝
      </div>
      <div class="card-title">
       Practice Worksheets
      </div>
      <div class="card-description">
       Printable practice materials
      </div>
     </div>
    </div>
   </div>
  </div>
  <!-- Chatbot Modal -->
  <div class="modal" id="chatbotModal">
   <div class="modal-content">
    <div class="modal-header">
     <h2>
      🤖 STEMify Assistant
     </h2>
     <span class="close" onclick="closeModal('chatbotModal')">
      ×
     </span>
    </div>
    <div style="height: 300px; overflow-y: auto; border: 1px solid #eee; padding: 15px; border-radius: 10px; margin-bottom: 15px;">
     <div style="background: #f0f0f0; padding: 10px; border-radius: 10px; margin-bottom: 10px;">
      <strong>
       🤖 STEMify Bot:
      </strong>
      Hello! I'm here to help you with your studies. What would you like to know?
     </div>
     <div style="background: #667eea; color: white; padding: 10px; border-radius: 10px; margin-bottom: 10px; margin-left: 50px;">
      <strong>
       You:
      </strong>
      How can I improve my math scores?
     </div>
     <div style="background: #f0f0f0; padding: 10px; border-radius: 10px; margin-bottom: 10px;">
      <strong>
       🤖 STEMify Bot:
      </strong>
      Great question! Here are some tips: 1) Practice daily for 30 minutes, 2) Use our interactive puzzles, 3) Watch our video lessons, 4) Take regular quizzes to test yourself. Would you like me to recommend specific resources?
     </div>
    </div>
    <div style="display: flex; gap: 10px;">
     <input placeholder="Type your message..." style="flex: 1; padding: 10px; border: 1px solid #ddd; border-radius: 5px;" type="text"/>
     <button style="padding: 10px 20px; background: #667eea; color: white; border: none; border-radius: 5px; cursor: pointer;">
      Send
     </button>
    </div>
   </div>
  </div>
  <!-- Attendance Modal for Teachers -->
  <div class="modal" id="attendanceModal">
   <div class="modal-content">
    <div class="modal-header">
     <h2>
      📝 Take Attendance - Class 10-A
     </h2>
     <span class="close" onclick="closeModal('attendanceModal')">
      ×
     </span>
    </div>
    <div style="max-height: 400px; overflow-y: auto;">
     <div class="leaderboard-item">
      <div>
       👨‍🎓 Arjun Sharma
      </div>
      <div>
       <input checked="" type="checkbox"/>
       Present
      </div>
     </div>
     <div class="leaderboard-item">
      <div>
       👩‍🎓 Priya Patel
      </div>
      <div>
       <input checked="" type="checkbox"/>
       Present
      </div>
     </div>
     <div class="leaderboard-item">
      <div>
       👨‍🎓 Rahul Gupta
      </div>
      <div>
       <input type="checkbox"/>
       Absent
      </div>
     </div>
     <div class="leaderboard-item">
      <div>
       👩‍🎓 Anjali Gupta
      </div>
      <div>
       <input checked="" type="checkbox"/>
       Present
      </div>
     </div>
     <div class="leaderboard-item">
      <div>
       👨‍🎓 Vikram Singh
      </div>
      <div>
       <input checked="" type="checkbox"/>
       Present
      </div>
     </div>
    </div>
    <button class="login-btn" style="margin-top: 20px;">
     Save Attendance
    </button>
   </div>
  </div>
  <!-- Create Test Modal -->
  <div class="modal" id="createTestModal">
   <div class="modal-content">
    <div class="modal-header">
     <h2>
      📝 Create Online Test
     </h2>
     <span class="close" onclick="closeModal('createTestModal')">
      ×
     </span>
    </div>
    <div class="form-group">
     <label>
      Test Title
     </label>
     <input placeholder="Enter test title" type="text"/>
    </div>
    <div class="form-group">
     <label>
      Subject
     </label>
     <select>
      <option>
       Mathematics
      </option>
      <option>
       Physics
      </option>
      <option>
       Chemistry
      </option>
      <option>
       Biology
      </option>
     </select>
    </div>
    <div class="form-group">
     <label>
      Date &amp; Time
     </label>
     <input type="datetime-local"/>
    </div>
    <div class="form-group">
     <label>
      Duration (minutes)
     </label>
     <input placeholder="60" type="number"/>
    </div>
    <div class="form-group">
     <label>
      Total Marks
     </label>
     <input placeholder="100" type="number"/>
    </div>
    <button class="login-btn">
     Create Test
    </button>
   </div>
  </div>
  <!-- Parent Progress Modal -->
  <div class="modal" id="parentProgressModal">
   <div class="modal-content">
    <div class="modal-header">
     <h2>
      📈 Rahul's Detailed Progress
     </h2>
     <span class="close" onclick="closeModal('parentProgressModal')">
      ×
     </span>
    </div>
    <div style="margin: 20px 0;">
     <h4>
      Overall Performance: 85% 📊
     </h4>
     <div class="progress-bar">
      <div class="progress-fill" style="width: 85%;">
      </div>
     </div>
    </div>
    <div class="stats-grid">
     <div class="stat-card">
      <div class="stat-number">
       12
      </div>
      <div>
       Tests Completed
      </div>
     </div>
     <div class="stat-card">
      <div class="stat-number">
       8
      </div>
      <div>
       Assignments Submitted
      </div>
     </div>
     <div class="stat-card">
      <div class="stat-number">
       94%
      </div>
      <div>
       Attendance Rate
      </div>
     </div>
     <div class="stat-card">
      <div class="stat-number">
       4.2
      </div>
      <div>
       Hours/Day Average
      </div>
     </div>
    </div>
   </div>
  </div>
  <!-- Time Spent Modal -->
  <div class="modal" id="timeSpentModal">
   <div class="modal-content">
    <div class="modal-header">
     <h2>
      ⏰ Time Tracking Report
     </h2>
     <span class="close" onclick="closeModal('timeSpentModal')">
      ×
     </span>
    </div>
    <div class="dashboard-grid">
     <div class="dashboard-card">
      <div class="card-icon">
       📊
      </div>
      <div class="card-title">
       Today
      </div>
      <div class="card-description">
       3.5 hours studied
      </div>
     </div>
     <div class="dashboard-card">
      <div class="card-icon">
       📅
      </div>
      <div class="card-title">
       This Week
      </div>
      <div class="card-description">
       28.5 hours total
      </div>
     </div>
     <div class="dashboard-card">
      <div class="card-icon">
       📈
      </div>
      <div class="card-title">
       Most Active Subject
      </div>
      <div class="card-description">
       Mathematics (45%)
      </div>
     </div>
     <div class="dashboard-card">
      <div class="card-icon">
       ⭐
      </div>
      <div class="card-title">
       Best Study Day
      </div>
      <div class="card-description">
       Monday (5.2 hrs)
      </div>
     </div>
    </div>
   </div>
  </div>
  <!-- Test Scores Modal -->
  <div class="modal" id="marksModal">
   <div class="modal-content">
    <div class="modal-header">
     <h2>
      📊 Recent Test Scores
     </h2>
     <span class="close" onclick="closeModal('marksModal')">
      ×
     </span>
    </div>
    <div class="leaderboard-item">
     <div>
      📊 Mathematics Quiz
     </div>
     <div style="color: green; font-weight: bold;">
      92/100
     </div>
    </div>
    <div class="leaderboard-item">
     <div>
      🔬 Physics Test
     </div>
     <div style="color: green; font-weight: bold;">
      88/100
     </div>
    </div>
    <div class="leaderboard-item">
     <div>
      🧪 Chemistry Assignment
     </div>
     <div style="color: orange; font-weight: bold;">
      76/100
     </div>
    </div>
    <div class="leaderboard-item">
     <div>
      🌱 Biology Quiz
     </div>
     <div style="color: green; font-weight: bold;">
      94/100
     </div>
    </div>
    <div class="leaderboard-item">
     <div>
      📚 English Essay
     </div>
     <div style="color: green; font-weight: bold;">
      87/100
     </div>
    </div>
   </div>
  </div>
  <script>
   let currentUser = null;
        let isOnline = navigator.onLine;

        // Check online/offline status
        window.addEventListener('online', () => {
            isOnline = true;
            document.getElementById('offlineIndicator').classList.remove('show');
        });

        window.addEventListener('offline', () => {
            isOnline = false;
            document.getElementById('offlineIndicator').classList.add('show');
        });

        // Initial offline check
        if (!isOnline) {
            document.getElementById('offlineIndicator').classList.add('show');
        }

        function switchTab(userType) {
            // Remove active class from all tabs and forms
            document.querySelectorAll('.login-tab').forEach(tab => tab.classList.remove('active'));
            document.querySelectorAll('.login-form').forEach(form => form.classList.remove('active'));
            
            // Add active class to selected tab and form
            event.target.classList.add('active');
            document.getElementById(userType + 'Login').classList.add('active');
        }

        function login(userType, userData) {
            currentUser = { type: userType, ...userData };
            document.getElementById('loginContainer').style.display = 'none';
            
            // Show appropriate dashboard
            document.querySelectorAll('.dashboard').forEach(dash => dash.classList.remove('active'));
            document.getElementById(userType + 'Dashboard').classList.add('active');
            
            // Save to local storage for persistence (simulated with variables for this demo)
            console.log('User logged in:', currentUser);
        }

        function logout() {
            currentUser = null;
            document.getElementById('loginContainer').style.display = 'block';
            document.querySelectorAll('.dashboard').forEach(dash => dash.classList.remove('active'));
        }

        function openModal(modalId) {
            document.getElementById(modalId).style.display = 'block';
        }

        function closeModal(modalId) {
            document.getElementById(modalId).style.display = 'none';
        }

        function switchClass(className) {
            console.log('Switched to class:', className);
            // Update UI based on selected class
        }

        // Handle form submissions
        document.getElementById('studentLogin').addEventListener('submit', function(e) {
            e.preventDefault();
            login('student', { name: 'Rahul', class: '10-A' });
        });

        document.getElementById('teacherLogin').addEventListener('submit', function(e) {
            e.preventDefault();
            login('teacher', { name: 'Mrs. Sharma', subject: 'Mathematics' });
        });

        document.getElementById('parentLogin').addEventListener('submit', function(e) {
            e.preventDefault();
            login('parent', { name: 'Mr. Gupta', child: 'Rahul Gupta' });
        });

        // Close modals when clicking outside
        window.addEventListener('click', function(event) {
            if (event.target.classList.contains('modal')) {
                event.target.style.display = 'none';
            }
        });

        // File upload handlers
        document.getElementById('videoUpload').addEventListener('change', function(e) {
            if (e.target.files.length > 0) {
                alert('Video uploaded successfully! (This is a demo)');
            }
        });

        document.getElementById('materialUpload').addEventListener('change', function(e) {
            if (e.target.files.length > 0) {
                alert('Study material uploaded successfully! (This is a demo)');
            }
        });

        // Gamification features
        function updatePoints(points) {
            const currentPoints = parseInt(document.getElementById('studentPoints').textContent.replace(',', ''));
            const newPoints = currentPoints + points;
            document.getElementById('studentPoints').textContent = newPoints.toLocaleString();
            
            // Update level based on points
            let level = 'Bronze';
            if (newPoints >= 2000) level = 'Platinum';
            else if (newPoints >= 1500) level = 'Gold';
            else if (newPoints >= 1000) level = 'Silver';
            
            document.getElementById('studentLevel').textContent = level;
        }

        // Simulate some interactions
        document.addEventListener('click', function(e) {
            if (e.target.classList.contains('dashboard-card') || e.target.classList.contains('subject-item')) {
                // Award points for engagement
                if (currentUser && currentUser.type === 'student') {
                    setTimeout(() => updatePoints(10), 500);
                }
            }
        });

        // Progressive Web App features
        if ('serviceWorker' in navigator) {
            window.addEventListener('load', function() {
                navigator.serviceWorker.register('/sw.js').then(function(registration) {
                    console.log('SW registered: ', registration);
                }).catch(function(registrationError) {
                    console.log('SW registration failed: ', registrationError);
                });
            });
        }

        // Data persistence simulation (in real app, use IndexedDB for offline storage)
        function saveUserData() {
            const userData = {
                user: currentUser,
                timestamp: Date.now()
            };
            // In real app: store in IndexedDB for offline access
            console.log('User data saved:', userData);
        }

        function loadUserData() {
            // In real app: load from IndexedDB
            console.log('User data loaded');
        }

        // Auto-save user progress periodically
        setInterval(saveUserData, 30000); // Save every 30 seconds

        // Responsive design adjustments
        function adjustForMobile() {
            if (window.innerWidth <= 768) {
                document.querySelector('.container').style.padding = '10px';
                document.querySelectorAll('.dashboard-grid').forEach(grid => {
                    grid.style.gridTemplateColumns = '1fr';
                });
            }
        }

        window.addEventListener('resize', adjustForMobile);
        adjustForMobile(); // Initial check

        // Initialize app
        document.addEventListener('DOMContentLoaded', function() {
            loadUserData();
            console.log('STEMify app initialized successfully!');
        });
  </script>
 </body>
</html>
