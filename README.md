<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>2 Subjects Daily - 3rd Sem IT Roadmap</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            min-height: 100vh;
            padding: 20px;
        }

        .container {
            max-width: 1200px;
            margin: 0 auto;
            background: white;
            border-radius: 20px;
            box-shadow: 0 20px 40px rgba(0,0,0,0.1);
            overflow: hidden;
        }

        .header {
            background: linear-gradient(135deg, #ff6b6b, #feca57);
            color: white;
            padding: 30px;
            text-align: center;
        }

        .header h1 {
            font-size: 2.5em;
            margin-bottom: 10px;
        }

        /* Daily Schedule Section */
        .daily-schedule {
            background: linear-gradient(135deg, #11998e, #38ef7d);
            padding: 30px;
            text-align: center;
        }

        .day-counter {
            font-size: 3em;
            font-weight: bold;
            margin-bottom: 10px;
            background: rgba(255,255,255,0.3);
            padding: 15px 30px;
            border-radius: 50px;
            display: inline-block;
        }

        .today-subjects {
            font-size: 1.5em;
            margin: 20px 0;
            font-weight: 500;
        }

        .schedule-controls {
            margin-top: 20px;
        }

        .btn {
            padding: 12px 25px;
            border: none;
            border-radius: 25px;
            font-size: 1.1em;
            cursor: pointer;
            margin: 0 10px;
            transition: all 0.3s ease;
        }

        .btn-primary {
            background: rgba(255,255,255,0.9);
            color: #11998e;
        }

        .btn-success {
            background: #4CAF50;
            color: white;
        }

        .btn:hover {
            transform: scale(1.05);
            box-shadow: 0 10px 20px rgba(0,0,0,0.2);
        }

        .progress-container {
            padding: 30px;
            background: #f8f9fa;
        }

        .overall-progress {
            text-align: center;
            margin-bottom: 30px;
        }

        .progress-circle {
            width: 150px;
            height: 150px;
            border-radius: 50%;
            background: conic-gradient(#4CAF50 0deg 0deg, #ddd 0deg 360deg);
            margin: 0 auto 20px;
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 2em;
            font-weight: bold;
            color: #4CAF50;
        }

        .today-focus {
            background: linear-gradient(135deg, #667eea, #764ba2);
            color: white;
            padding: 25px;
            margin: 20px 0;
            border-radius: 15px;
            text-align: center;
        }

        .subjects-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(350px, 1fr));
            gap: 20px;
            margin-top: 30px;
        }

        .subject-card {
            background: white;
            border-radius: 15px;
            padding: 25px;
            box-shadow: 0 10px 30px rgba(0,0,0,0.1);
            transition: all 0.3s ease;
            position: relative;
            overflow: hidden;
        }

        .subject-card::before {
            content: '';
            position: absolute;
            top: 0;
            left: 0;
            right: 0;
            height: 5px;
        }

        .subject-card.today::before {
            height: 8px;
            background: linear-gradient(90deg, #ff6b6b, #feca57);
            animation: pulse 2s infinite;
        }

        @keyframes pulse {
            0%, 100% { opacity: 1; }
            50% { opacity: 0.7; }
        }

        .subject-card:hover {
            transform: translateY(-5px);
            box-shadow: 0 20px 40px rgba(0,0,0,0.15);
        }

        .subject-header {
            display: flex;
            justify-content: space-between;
            align-items: center;
            margin-bottom: 20px;
        }

        .subject-title {
            font-size: 1.4em;
            font-weight: bold;
            color: #333;
        }

        .subject-progress {
            font-size: 1.2em;
            font-weight: bold;
        }

        .lectures-container {
            display: flex;
            flex-wrap: wrap;
            gap: 8px;
            margin-bottom: 20px;
        }

        .lecture {
            padding: 8px 12px;
            border-radius: 20px;
            font-size: 0.85em;
            font-weight: 500;
            cursor: pointer;
            transition: all 0.3s ease;
            min-width: 50px;
            text-align: center;
        }

        .lecture.completed {
            background: #4CAF50;
            color: white;
        }

        .lecture.pending {
            background: #f1f3f4;
            color: #666;
            border: 2px solid #e0e0e0;
        }

        .lecture:hover {
            transform: scale(1.1);
        }

        .daily-target {
            background: #fff3cd;
            border: 2px solid #ffeaa7;
            padding: 15px;
            border-radius: 10px;
            margin-top: 15px;
            text-align: center;
            font-weight: bold;
            color: #856404;
        }

        @media (max-width: 768px) {
            .subjects-grid {
                grid-template-columns: 1fr;
            }
            .day-counter {
                font-size: 2em;
            }
        }
    </style>
</head>
<body>
    <div class="container">
        <div class="header">
            <h1>📚 2 Subjects Daily Plan</h1>
            <p>3rd Sem IT | 19 Lectures | Perfect for Mid Exams!</p>
        </div>

        <div class="daily-schedule">
            <div class="day-counter" id="dayCounter">Day 1</div>
            <div class="today-subjects" id="todaySubjects">
                📖 Intro to Programming + 🔢 Linear Algebra
            </div>
            <div class="schedule-controls">
                <button class="btn btn-primary" onclick="previousDay()">⬅️ Previous</button>
                <button class="btn btn-success" onclick="nextDay()">Next ➡️</button>
                <button class="btn btn-primary" onclick="todayDay()">🏠 Today</button>
            </div>
        </div>

        <div class="progress-container">
            <div class="overall-progress">
                <div class="progress-circle" id="overallProgress">0%</div>
                <div style="font-size: 1.1em; color: #666; margin-top: 10px;">Overall Progress</div>
            </div>

            <div class="today-focus">
                <h3>🎯 Today's Focus (2 Subjects Only)</h3>
                <p id="todayTarget">Complete 4-6 lectures from today's subjects!</p>
            </div>

            <div class="subjects-grid" id="subjectsGrid"></div>
        </div>
    </div>

    <script>
        const subjects = [
            { name: "📖 Introduction to Programming", color: "#FF6B6B", short: "Prog" },
            { name: "🔢 Linear Algebra", color: "#4ECDC4", short: "LA" },
            { name: "📡 Data Communication", color: "#45B7D1", short: "DC" },
            { name: "🗣️ Mass Communication", color: "#FECA57", short: "MC" },
            { name: "💻 Software Engineering", color: "#FF9FF3", short: "SE" },
            { name: "👔 Principle of Management", color: "#54A0FF", short: "POM" }
        ];

        let currentDay = parseInt(localStorage.getItem('currentDay')) || 0;
        let progressData = JSON.parse(localStorage.getItem('studyProgress')) || 
                          subjects.map(() => ({lectures: Array(19).fill(false)}));

        const dailyPairs = [
            [0, 1], // Prog + LA
            [2, 3], // DC + MC  
            [4, 5], // SE + POM
            [0, 2], // Prog + DC
            [1, 4], // LA + SE
            [3, 5]  // MC + POM
        ];

        function saveProgress() {
            localStorage.setItem('studyProgress', JSON.stringify(progressData));
            localStorage.setItem('currentDay', currentDay);
        }

        function updateOverallProgress() {
            const totalLectures = subjects.length * 19;
            const completedLectures = progressData.reduce((acc, sub) => {
                return acc + sub.lectures.filter(l => l).length;
            }, 0);
            
            const percentage = Math.round((completedLectures / totalLectures) * 100);
            document.getElementById('overallProgress').style.background = 
                `conic-gradient(#4CAF50 0deg ${percentage * 3.6}deg, #ddd 0deg 360deg)`;
            document.getElementById('overallProgress').textContent = `${percentage}%`;
        }

        function getTodaySubjects() {
            const pair = dailyPairs[currentDay % dailyPairs.length];
            return pair.map(idx => subjects[idx]);
        }

        function updateDailyDisplay() {
            document.getElementById('dayCounter').textContent = `Day ${currentDay + 1}`;
            
            const todaySubs = getTodaySubjects();
            document.getElementById('todaySubjects').innerHTML = 
                `${todaySubs[0].name} + ${todaySubs[1].name}`;
            
            document.getElementById('todayTarget').textContent = 
                `🎯 Target: Complete 4-6 lectures from ${todaySubs[0].short} + ${todaySubs[1].short}`;
        }

        function createSubjectCard(subject, index, isToday) {
            const subjectDiv = document.createElement('div');
            subjectDiv.className = `subject-card ${isToday ? 'today' : ''}`;
            subjectDiv.style.borderLeft = `5px solid ${subject.color}`;

            const completedLectures = progressData[index].lectures.filter(l => l).length;
            const subjectProgress = Math.round((completedLectures / 19) * 100);

            const dailyTarget = isToday ? 
                `<div class="daily-target">
                    🔥 TODAY'S SUBJECT - Target: 4-6 Lectures
                </div>` : '';

            subjectDiv.innerHTML = `
                <div class="subject-header">
                    <div class="subject-title">${subject.name}</div>
                    <div class="subject-progress" style="color: ${subject.color}">
                        ${completedLectures}/19 (${subjectProgress}%)
                    </div>
                </div>
                
                <div class="lectures-container">
                    ${progressData[index].lectures.map((completed, lecIndex) => 
                        `<div class="lecture ${completed ? 'completed' : 'pending'}"
                             onclick="toggleLecture(${index}, ${lecIndex})">
                            L${lecIndex + 1}
                        </div>`
                    ).join('')}
                </div>
                ${dailyTarget}
            `;

            return subjectDiv;
        }

        function renderSubjects() {
            const grid = document.getElementById('subjectsGrid');
            grid.innerHTML = '';
            
            // Show all subjects but highlight today's 2
            const todayIndices = dailyPairs[currentDay % dailyPairs.length];
            subjects.forEach((subject, index) => {
                const isToday = todayIndices.includes(index);
                grid.appendChild(createSubjectCard(subject, index, isToday));
            });
            
            updateOverallProgress();
        }

        function toggleLecture(subjectIndex, lectureIndex) {
            progressData[subjectIndex].lectures[lectureIndex] = !progressData[subjectIndex].lectures[lectureIndex];
            saveProgress();
            renderSubjects();
        }

        function nextDay() {
            currentDay++;
            saveProgress();
            updateDailyDisplay();
            renderSubjects();
        }

        function previousDay() {
            if (currentDay > 0) {
                currentDay--;
                saveProgress();
                updateDailyDisplay();
                renderSubjects();
            }
        }

        function todayDay() {
            currentDay = parseInt(localStorage.getItem('currentDay')) || 0;
            updateDailyDisplay();
            renderSubjects();
        }

        // Initialize
        updateDailyDisplay();
        renderSubjects();
    </script>
</body>
</html>
