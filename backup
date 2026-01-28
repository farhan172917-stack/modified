// ========================================
// AUTHENTICATION FUNCTIONS
// ========================================

// Admin login (fixed credentials)
function loginAdmin(username, password) {
    if (username === 'admin' && password === 'admin123') {
        sessionStorage.setItem('loggedInUser', 'admin');
        sessionStorage.setItem('role', 'admin');
        return true;
    }
    return false;
}

// Student login (check against localStorage)
function loginStudent(username, password) {
    const students = getStudents();
    const student = students.find(s => s.username === username && s.password === password);
    
    if (student) {
        sessionStorage.setItem('loggedInUser', student.username);
        sessionStorage.setItem('role', 'student');
        return true;
    }
    return false;
}

// Check if user is authenticated
function checkAuth() {
    return sessionStorage.getItem('loggedInUser') !== null;
}

// Get current user role
function getRole() {
    return sessionStorage.getItem('role');
}

// Get current logged-in student
function getCurrentStudent() {
    const username = sessionStorage.getItem('loggedInUser');
    const students = getStudents();
    return students.find(s => s.username === username);
}

// Logout function
function logout() {
    sessionStorage.clear();
    window.location.href = 'index.html';
}

// ========================================
// LOCALSTORAGE HELPER FUNCTIONS
// ========================================

function getStudents() {
    return JSON.parse(localStorage.getItem('students')) || [];
}

function saveStudents(students) {
    localStorage.setItem('students', JSON.stringify(students));
}

function getCourses() {
    return JSON.parse(localStorage.getItem('courses')) || [];
}

function saveCourses(courses) {
    localStorage.setItem('courses', JSON.stringify(courses));
}

function getAttendance() {
    return JSON.parse(localStorage.getItem('attendance')) || [];
}

function saveAttendance(attendance) {
    localStorage.setItem('attendance', JSON.stringify(attendance));
}

function getTimetable() {
    return JSON.parse(localStorage.getItem('timetable')) || [];
}

function saveTimetable(timetable) {
    localStorage.setItem('timetable', JSON.stringify(timetable));
}

function getNotices() {
    return JSON.parse(localStorage.getItem('notices')) || [];
}

function saveNotices(notices) {
    localStorage.setItem('notices', JSON.stringify(notices));
}

// ========================================
// STUDENT CRUD OPERATIONS
// ========================================

function addStudent(student) {
    const students = getStudents();
    student.id = Date.now().toString();
    students.push(student);
    saveStudents(students);
}

function deleteStudent(id) {
    const students = getStudents().filter(s => s.id !== id);
    saveStudents(students);
}

// ========================================
// COURSE CRUD OPERATIONS
// ========================================

function addCourse(course) {
    const courses = getCourses();
    course.id = Date.now().toString();
    courses.push(course);
    saveCourses(courses);
}

function deleteCourse(id) {
    const courses = getCourses().filter(c => c.id !== id);
    saveCourses(courses);
}

// ========================================
// ATTENDANCE OPERATIONS
// ========================================

function markAttendance(attendance) {
    const records = getAttendance();
    const key = `${attendance.studentId}_${attendance.courseId}`;
    
    let record = records.find(r => r.studentId === attendance.studentId && r.courseId === attendance.courseId);
    
    if (!record) {
        record = {
            studentId: attendance.studentId,
            courseId: attendance.courseId,
            present: 0,
            absent: 0
        };
        records.push(record);
    }
    
    if (attendance.status === 'present') {
        record.present++;
    } else {
        record.absent++;
    }
    
    saveAttendance(records);
}

function getStudentAttendance(studentId) {
    return getAttendance().filter(a => a.studentId === studentId);
}

// ========================================
// TIMETABLE OPERATIONS
// ========================================

function addTimetableEntry(entry) {
    const timetable = getTimetable();
    entry.id = Date.now().toString();
    timetable.push(entry);
    saveTimetable(timetable);
}

function deleteTimetableEntry(id) {
    const timetable = getTimetable().filter(t => t.id !== id);
    saveTimetable(timetable);
}

function getStudentTimetable(semester) {
    return getTimetable().filter(t => t.semester === semester);
}

// ========================================
// NOTICE OPERATIONS
// ========================================

function addNotice(notice) {
    const notices = getNotices();
    notice.id = Date.now().toString();
    notice.date = new Date().toLocaleDateString();
    notices.unshift(notice);
    saveNotices(notices);
}

function deleteNotice(id) {
    const notices = getNotices().filter(n => n.id !== id);
    saveNotices(notices);
}

// ========================================
// ADMIN PANEL RENDER FUNCTIONS
// ========================================

function loadStudentsTable() {
    const students = getStudents();
    const tbody = document.getElementById('studentsTableBody');
    
    if (!tbody) return;
    
    tbody.innerHTML = students.map(s => `
        <tr>
            <td>${s.name}</td>
            <td>${s.username}</td>
            <td>${s.semester}</td>
            <td>
                <button class="btn-delete" onclick="deleteStudentAndReload('${s.id}')">Delete</button>
            </td>
        </tr>
    `).join('');
}

function deleteStudentAndReload(id) {
    if (confirm('Are you sure you want to delete this student?')) {
        deleteStudent(id);
        loadStudentsTable();
    }
}

function loadCoursesTable() {
    const courses = getCourses();
    const tbody = document.getElementById('coursesTableBody');
    
    if (!tbody) return;
    
    tbody.innerHTML = courses.map(c => `
        <tr>
            <td>${c.code}</td>
            <td>${c.name}</td>
            <td>${c.teacher}</td>
            <td>${c.semester}</td>
            <td>
                <button class="btn-delete" onclick="deleteCourseAndReload('${c.id}')">Delete</button>
            </td>
        </tr>
    `).join('');
}

function deleteCourseAndReload(id) {
    if (confirm('Are you sure you want to delete this course?')) {
        deleteCourse(id);
        loadCoursesTable();
    }
}

function loadAttendanceTable() {
    const attendance = getAttendance();
    const students = getStudents();
    const courses = getCourses();
    const tbody = document.getElementById('attendanceTableBody');
    
    if (!tbody) return;
    
    if (attendance.length === 0) {
        tbody.innerHTML = '<tr><td colspan="6" style="text-align: center; color: #999;">No attendance records yet. Start marking attendance above.</td></tr>';
        return;
    }
    
    tbody.innerHTML = attendance.map(a => {
        const student = students.find(s => s.id === a.studentId);
        const course = courses.find(c => c.id === a.courseId);
        const total = a.present + a.absent;
        const percentage = total > 0 ? ((a.present / total) * 100).toFixed(1) : 0;
        
        return `
            <tr>
                <td>${student ? student.name : 'Unknown Student'}</td>
                <td>${course ? course.name : 'Unknown Course'}</td>
                <td style="color: green; font-weight: bold;">${a.present}</td>
                <td style="color: red; font-weight: bold;">${a.absent}</td>
                <td>${total}</td>
                <td><strong>${percentage}%</strong></td>
            </tr>
        `;
    }).join('');
}

function loadTimetableTable() {
    const timetable = getTimetable();
    const courses = getCourses();
    const tbody = document.getElementById('timetableTableBody');
    
    if (!tbody) return;
    
    tbody.innerHTML = timetable.map(t => {
        const course = courses.find(c => c.id === t.courseId);
        return `
            <tr>
                <td>${t.day}</td>
                <td>${t.time}</td>
                <td>${course ? course.name : 'Unknown'}</td>
                <td>${t.semester}</td>
                <td>
                    <button class="btn-delete" onclick="deleteTimetableAndReload('${t.id}')">Delete</button>
                </td>
            </tr>
        `;
    }).join('');
}

function deleteTimetableAndReload(id) {
    if (confirm('Are you sure you want to delete this timetable entry?')) {
        deleteTimetableEntry(id);
        loadTimetableTable();
    }
}

function loadNoticesGrid() {
    const notices = getNotices();
    const grid = document.getElementById('noticesGrid');
    
    if (!grid) return;
    
    grid.innerHTML = notices.map(n => `
        <div class="notice-card">
            <h4>${n.title}</h4>
            <p>${n.description}</p>
            <div class="notice-date">${n.date}</div>
            <button class="btn-delete" style="margin-top: 10px;" onclick="deleteNoticeAndReload('${n.id}')">Delete</button>
        </div>
    `).join('');
}

function deleteNoticeAndReload(id) {
    if (confirm('Are you sure you want to delete this notice?')) {
        deleteNotice(id);
        loadNoticesGrid();
    }
}

// ========================================
// POPULATE DROPDOWNS
// ========================================

function populateDropdowns() {
    const students = getStudents();
    const courses = getCourses();
    
    // Populate student dropdown
    const studentSelect = document.getElementById('attendanceStudent');
    if (studentSelect) {
        studentSelect.innerHTML = '<option value="">-- Choose a Student --</option>' +
            students.map(s => `<option value="${s.id}">${s.name} (Sem ${s.semester})</option>`).join('');
    }
    
    // Populate course dropdown
    const courseSelect = document.getElementById('attendanceCourse');
    if (courseSelect) {
        courseSelect.innerHTML = '<option value="">-- Choose a Course --</option>' +
            courses.map(c => `<option value="${c.id}">${c.name} (${c.code})</option>`).join('');
    }
}

function populateTimetableCourses() {
    const courses = getCourses();
    const select = document.getElementById('timetableCourse');
    
    if (select) {
        select.innerHTML = '<option value="">Select Course</option>' +
            courses.map(c => `<option value="${c.id}">${c.name}</option>`).join('');
    }
}

// ========================================
// STUDENT DASHBOARD FUNCTIONS
// ========================================

function loadDashboard(student) {
    const courses = getCourses().filter(c => c.semester === student.semester);
    const attendance = getStudentAttendance(student.id);
    
    // Calculate overall attendance
    let totalPresent = 0;
    let totalAbsent = 0;
    attendance.forEach(a => {
        totalPresent += a.present;
        totalAbsent += a.absent;
    });
    const total = totalPresent + totalAbsent;
    const percentage = total > 0 ? ((totalPresent / total) * 100).toFixed(1) : 0;
    
    document.getElementById('overallAttendance').textContent = percentage + '%';
    document.getElementById('totalCourses').textContent = courses.length;
    
    // Today's classes
    const today = new Date().toLocaleDateString('en-US', { weekday: 'long' });
    const todayClasses = getTimetable().filter(t => t.day === today && t.semester === student.semester);
    document.getElementById('todayClasses').textContent = todayClasses.length;
    
    const todayList = document.getElementById('todayClassesList');
    if (todayClasses.length === 0) {
        todayList.innerHTML = '<p style="color: #666;">No classes scheduled for today</p>';
    } else {
        todayList.innerHTML = todayClasses.map(t => {
            const course = courses.find(c => c.id === t.courseId);
            return `
                <div class="class-item">
                    <div class="class-time">${t.time}</div>
                    <div class="class-name">${course ? course.name : 'Unknown Course'}</div>
                </div>
            `;
        }).join('');
    }
    
    // Latest notices
    const notices = getNotices().slice(0, 3);
    const noticesList = document.getElementById('latestNotices');
    if (notices.length === 0) {
        noticesList.innerHTML = '<p style="color: #666;">No notices available</p>';
    } else {
        noticesList.innerHTML = notices.map(n => `
            <div class="notice-card">
                <h4>${n.title}</h4>
                <p>${n.description}</p>
                <div class="notice-date">${n.date}</div>
            </div>
        `).join('');
    }
}

function loadStudentCourses(student) {
    const courses = getCourses().filter(c => c.semester === student.semester);
    const tbody = document.getElementById('coursesTableBody');
    
    if (!tbody) return;
    
    if (courses.length === 0) {
        tbody.innerHTML = '<tr><td colspan="4" style="text-align: center;">No courses available</td></tr>';
    } else {
        tbody.innerHTML = courses.map(c => `
            <tr>
                <td>${c.code}</td>
                <td>${c.name}</td>
                <td>${c.teacher}</td>
                <td>${c.semester}</td>
            </tr>
        `).join('');
    }
}

function loadStudentAttendance(student) {
    const attendance = getStudentAttendance(student.id);
    const courses = getCourses();
    const tbody = document.getElementById('attendanceTableBody');
    
    if (!tbody) return;
    
    if (attendance.length === 0) {
        tbody.innerHTML = '<tr><td colspan="5" style="text-align: center;">No attendance records</td></tr>';
    } else {
        tbody.innerHTML = attendance.map(a => {
            const course = courses.find(c => c.id === a.courseId);
            const total = a.present + a.absent;
            const percentage = total > 0 ? ((a.present / total) * 100).toFixed(1) : 0;
            
            return `
                <tr>
                    <td>${course ? course.name : 'Unknown'}</td>
                    <td>${total}</td>
                    <td>${a.present}</td>
                    <td>${a.absent}</td>
                    <td>${percentage}%</td>
                </tr>
            `;
        }).join('');
    }
}

function loadStudentTimetable(student) {
    const timetable = getStudentTimetable(student.semester);
    const courses = getCourses();
    const grid = document.getElementById('timetableGrid');
    
    if (!grid) return;
    
    const days = ['Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday'];
    
    grid.innerHTML = days.map(day => {
        const dayClasses = timetable.filter(t => t.day === day);
        
        return `
            <div class="day-schedule">
                <h4>${day}</h4>
                ${dayClasses.length === 0 ? '<p style="color: #999;">No classes</p>' : 
                    dayClasses.map(t => {
                        const course = courses.find(c => c.id === t.courseId);
                        return `
                            <div class="class-item">
                                <div class="class-time">${t.time}</div>
                                <div class="class-name">${course ? course.name : 'Unknown'}</div>
                            </div>
                        `;
                    }).join('')
                }
            </div>
        `;
    }).join('');
}

function loadStudentNotices() {
    const notices = getNotices();
    const list = document.getElementById('noticesList');
    
    if (!list) return;
    
    if (notices.length === 0) {
        list.innerHTML = '<p style="color: #666;">No notices available</p>';
    } else {
        list.innerHTML = notices.map(n => `
            <div class="notice-card">
                <h4>${n.title}</h4>
                <p>${n.description}</p>
                <div class="notice-date">${n.date}</div>
            </div>
        `).join('');
    }
}