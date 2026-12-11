<!DOCTYPE html>
<html lang="bn">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>ভিডিও হাব - অ্যাডমিন সুরক্ষিত প্ল্যাটফর্ম</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
        }

        body {
            background-color: #f0f2f5;
            color: #1c1e21;
            line-height: 1.6;
        }

        header {
            background: linear-gradient(135deg, #1e3c72, #2a5298);
            color: #fff;
            padding: 15px 5%;
            display: flex;
            justify-content: space-between;
            align-items: center;
            position: sticky;
            top: 0;
            z-index: 1000;
            box-shadow: 0 2px 10px rgba(0,0,0,0.15);
        }

        .logo {
            font-size: 1.5rem;
            font-weight: bold;
        }

        .header-actions {
            display: flex;
            gap: 10px;
            align-items: center;
        }

        .admin-btn {
            background: rgba(255, 255, 255, 0.2);
            color: #fff;
            border: 1px solid rgba(255, 255, 255, 0.5);
            padding: 7px 16px;
            border-radius: 20px;
            font-weight: bold;
            cursor: pointer;
            transition: 0.3s;
        }

        .admin-btn:hover {
            background: rgba(255, 255, 255, 0.35);
        }

        .logout-btn {
            background: #ff4757;
            border: none;
        }

        .container {
            max-width: 1200px;
            margin: 25px auto;
            padding: 0 15px;
        }

        /* অ্যাডমিন আপলোড সেকশন (ডিফল্টভাবে লুকানো) */
        .upload-box {
            display: none;
            background: #fff;
            padding: 25px;
            border-radius: 12px;
            box-shadow: 0 4px 12px rgba(0,0,0,0.08);
            margin-bottom: 30px;
            border-top: 4px solid #2ed573;
        }

        .upload-box h2 {
            margin-bottom: 15px;
            color: #1e3c72;
            font-size: 1.3rem;
            display: flex;
            justify-content: space-between;
            align-items: center;
        }

        .admin-badge {
            background: #2ed573;
            color: #fff;
            font-size: 0.75rem;
            padding: 4px 10px;
            border-radius: 12px;
        }

        .form-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(220px, 1fr));
            gap: 15px;
            margin-bottom: 15px;
        }

        input[type="text"], input[type="password"], select, input[type="file"] {
            width: 100%;
            padding: 10px 12px;
            border: 1px solid #ccd0d5;
            border-radius: 8px;
            font-size: 0.95rem;
            background: #f8f9fa;
        }

        .submit-btn {
            background: #2ed573;
            color: #fff;
            border: none;
            padding: 12px 25px;
            border-radius: 8px;
            font-size: 1rem;
            font-weight: bold;
            cursor: pointer;
            width: 100%;
            transition: 0.3s;
        }

        .submit-btn:disabled {
            background: #95a5a6;
            cursor: not-allowed;
        }

        /* প্রোগ্রেস বার */
        .progress-container {
            display: none;
            margin-top: 15px;
            background: #e4e6eb;
            border-radius: 8px;
            overflow: hidden;
            height: 24px;
        }

        .progress-bar {
            height: 100%;
            width: 0%;
            background: #2a5298;
            color: #fff;
            text-align: center;
            font-size: 0.85rem;
            line-height: 24px;
            transition: width 0.2s;
        }

        /* পাসওয়ার্ড লগইন পপআপ (Modal) */
        .modal-overlay {
            display: none;
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            background: rgba(0, 0, 0, 0.6);
            z-index: 2000;
            justify-content: center;
            align-items: center;
        }

        .modal-box {
            background: #fff;
            padding: 25px;
            border-radius: 12px;
            width: 90%;
            max-width: 380px;
            box-shadow: 0 10px 25px rgba(0,0,0,0.2);
            text-align: center;
        }

        .modal-box h3 {
            margin-bottom: 15px;
            color: #1e3c72;
        }

        .modal-actions {
            display: flex;
            gap: 10px;
            margin-top: 15px;
        }

        .btn-confirm {
            flex: 1;
            background: #2a5298;
            color: #fff;
            border: none;
            padding: 10px;
            border-radius: 6px;
            font-weight: bold;
            cursor: pointer;
        }

        .btn-cancel {
            flex: 1;
            background: #e4e6eb;
            color: #333;
            border: none;
            padding: 10px;
            border-radius: 6px;
            font-weight: bold;
            cursor: pointer;
        }

        /* ফিল্টার ও সার্চ বার */
        .filter-bar {
            display: flex;
            flex-wrap: wrap;
            justify-content: space-between;
            align-items: center;
            gap: 15px;
            margin-bottom: 20px;
            background: #fff;
            padding: 15px;
            border-radius: 10px;
            box-shadow: 0 2px 6px rgba(0,0,0,0.05);
        }

        .categories {
            display: flex;
            gap: 8px;
            flex-wrap: wrap;
        }

        .cat-btn {
            background: #e4e6eb;
            border: none;
            padding: 7px 15px;
            border-radius: 20px;
            cursor: pointer;
            font-size: 0.9rem;
            font-weight: 500;
        }

        .cat-btn.active, .cat-btn:hover {
            background: #2a5298;
            color: #fff;
        }

        .search-input {
            max-width: 280px;
        }

        /* ভিডিও গ্রিড */
        .video-grid {
            display: grid;
            grid-template-columns: repeat(auto-fill, minmax(300px, 1fr));
            gap: 20px;
        }

        .video-card {
            background: #fff;
            border-radius: 12px;
            overflow: hidden;
            box-shadow: 0 4px 10px rgba(0,0,0,0.08);
            display: flex;
            flex-direction: column;
        }

        video {
            width: 100%;
            height: 190px;
            background: #000;
            object-fit: cover;
        }

        .card-body {
            padding: 15px;
            flex-grow: 1;
            display: flex;
            flex-direction: column;
            justify-content: space-between;
        }

        .badge {
            display: inline-block;
            background: #e7f3ff;
            color: #1877f2;
            padding: 3px 10px;
            border-radius: 12px;
            font-size: 0.75rem;
            font-weight: bold;
            margin-bottom: 8px;
            width: fit-content;
        }

        .video-title {
            font-size: 1.1rem;
            font-weight: bold;
            margin-bottom: 6px;
        }

        .video-meta {
            font-size: 0.8rem;
            color: #65676b;
            margin-bottom: 15px;
        }

        .card-actions {
            display: flex;
            gap: 10px;
        }

        .download-btn {
            flex: 1;
            background: #1877f2;
            color: #fff;
            text-align: center;
            text-decoration: none;
            padding: 9px;
            border-radius: 6px;
            font-size: 0.9rem;
            font-weight: bold;
            cursor: pointer;
            border: none;
        }

        .delete-btn {
            background: #ff4757;
            color: #fff;
            border: none;
            padding: 9px 12px;
            border-radius: 6px;
            cursor: pointer;
        }

        .empty-msg {
            text-align: center;
            grid-column: 1 / -1;
            padding: 40px;
            color: #65676b;
            background: #fff;
            border-radius: 10px;
        }

        footer {
            text-align: center;
            padding: 20px;
            margin-top: 40px;
            color: #65676b;
            font-size: 0.9rem;
        }
    </style>
</head>
<body>

    <header>
        <div class="logo">🎬 ভিডিও হাব</div>
        <div class="header-actions">
            <button id="adminLoginBtn" class="admin-btn">🔒 অ্যাডমিন লগইন</button>
            <button id="adminLogoutBtn" class="admin-btn logout-btn" style="display: none;">🚪 লগআউট</button>
        </div>
    </header>

    <!-- অ্যাডমিন পাসওয়ার্ড পপআপ -->
    <div class="modal-overlay" id="loginModal">
        <div class="modal-box">
            <h3>অ্যাডমিন যাচাইকরণ</h3>
            <input type="password" id="adminPasswordInput" placeholder="অ্যাডমিন পাসওয়ার্ড লিখুন...">
            <div class="modal-actions">
                <button class="btn-cancel" id="closeModalBtn">বাতিল</button>
                <button class="btn-confirm" id="verifyPasswordBtn">লগইন করুন</button>
            </div>
        </div>
    </div>

    <div class="container">
        <!-- শুধুমাত্র অ্যাডমিন লগইন করলে এটি দেখা যাবে -->
        <div class="upload-box" id="adminUploadSection">
            <h2>
                <span>ক্লাউডে ভিডিও আপলোড করুন</span>
                <span class="admin-badge">অ্যাডমিন মোড চালু</span>
            </h2>
            <form id="uploadForm">
                <div class="form-grid">
                    <input type="text" id="videoTitle" placeholder="ভিডিওর শিরোনাম লিখুন..." required>
                    
                    <select id="videoCategory" required>
                        <option value="">ক্যাটাগরি নির্বাচন করুন</option>
                        <option value="বিনোদন">বিনোদন (Entertainment)</option>
                        <option value="শিক্ষামূলক">শিক্ষামূলক (Educational)</option>
                        <option value="ইসলামিক">ইসলামিক (Islamic)</option>
                        <option value="রিলস/শর্টস">রিলস / শর্টস (Reels/Shorts)</option>
                        <option value="গান ও নাটক">গান ও নাটক (Music/Drama)</option>
                        <option value="অন্যান্য">অন্যান্য (Others)</option>
                    </select>

                    <input type="file" id="videoFile" accept="video/*" required>
                </div>
                <button type="submit" id="submitBtn" class="submit-btn">ভিডিও আপলোড ও পাবলিশ করুন</button>
                
                <div class="progress-container" id="progressContainer">
                    <div class="progress-bar" id="progressBar">0%</div>
                </div>
            </form>
        </div>

        <!-- ক্যাটাগরি ও সার্চ (সবার জন্য উন্মুক্ত) -->
        <div class="filter-bar">
            <div class="categories" id="categoryButtons">
                <button class="cat-btn active" data-cat="সব">সব ভিডিও</button>
                <button class="cat-btn" data-cat="বিনোদন">বিনোদন</button>
                <button class="cat-btn" data-cat="শিক্ষামূলক">শিক্ষামূলক</button>
                <button class="cat-btn" data-cat="ইসলামিক">ইসলামিক</button>
                <button class="cat-btn" data-cat="রিলস/শর্টস">রিলস/শর্টস</button>
                <button class="cat-btn" data-cat="গান ও নাটক">গান ও নাটক</button>
                <button class="cat-btn" data-cat="অন্যান্য">অন্যান্য</button>
            </div>
            <input type="text" id="searchInput" class="search-input" placeholder="ভিডিও খুঁজুন...">
        </div>

        <!-- ভিডিও গ্রিড -->
        <div class="video-grid" id="videoGrid">
            <div class="empty-msg">ভিডিও লোড হচ্ছে...</div>
        </div>
    </div>

    <footer>
        <p>&copy; ২০২৬ ভিডিও হাব। সর্বস্বত্ব সংরক্ষিত।</p>
    </footer>

    <!-- Firebase SDK (Modular v10) -->
    <script type="module">
        import { initializeApp } from "https://www.gstatic.com/firebasejs/10.12.2/firebase-app.js";
        import { getFirestore, collection, addDoc, onSnapshot, query, orderBy, deleteDoc, doc, serverTimestamp } from "https://www.gstatic.com/firebasejs/10.12.2/firebase-firestore.js";
        import { getStorage, ref, uploadBytesResumable, getDownloadURL, deleteObject } from "https://www.gstatic.com/firebasejs/10.12.2/firebase-storage.js";

        // 🔐 আপনার অ্যাডমিন পাসওয়ার্ড এখানে সেট করুন (পরিবর্তন করে নিন)
        const ADMIN_PASSWORD = "admin1234";

        // ⚠️ নিচে আপনার নিজস্ব Firebase প্রজেক্টের কনফিগারেশন কোড বসান
        const firebaseConfig = {
            apiKey: "YOUR_API_KEY",
            authDomain: "YOUR_PROJECT_ID.firebaseapp.com",
            projectId: "YOUR_PROJECT_ID",
            storageBucket: "YOUR_PROJECT_ID.appspot.com",
            messagingSenderId: "YOUR_MESSAGING_SENDER_ID",
            appId: "YOUR_APP_ID"
        };

        const app = initializeApp(firebaseConfig);
        const db = getFirestore(app);
        const storage = getStorage(app);

        let allVideos = [];
        let currentCategory = "সব";
        let isAdmin = sessionStorage.getItem('isVideoHubAdmin') === 'true';

        // DOM এলিমেন্টসমূহ
        const videoGrid = document.getElementById('videoGrid');
        const uploadForm = document.getElementById('uploadForm');
        const submitBtn = document.getElementById('submitBtn');
        const progressContainer = document.getElementById('progressContainer');
        const progressBar = document.getElementById('progressBar');
        const searchInput = document.getElementById('searchInput');
        const catButtons = document.querySelectorAll('.cat-btn');

        const adminLoginBtn = document.getElementById('adminLoginBtn');
        const adminLogoutBtn = document.getElementById('adminLogoutBtn');
        const adminUploadSection = document.getElementById('adminUploadSection');
        const loginModal = document.getElementById('loginModal');
        const adminPasswordInput = document.getElementById('adminPasswordInput');
        const verifyPasswordBtn = document.getElementById('verifyPasswordBtn');
        const closeModalBtn = document.getElementById('closeModalBtn');

        // অ্যাডমিন UI আপডেট ফাংশন
        function updateAdminUI() {
            if (isAdmin) {
                adminUploadSection.style.display = 'block';
                adminLoginBtn.style.display = 'none';
                adminLogoutBtn.style.display = 'inline-block';
            } else {
                adminUploadSection.style.display = 'none';
                adminLoginBtn.style.display = 'inline-block';
                adminLogoutBtn.style.display = 'none';
            }
            renderVideos();
        }

        // লগইন মডাল ইভেন্টসমূহ
        adminLoginBtn.addEventListener('click', () => {
            loginModal.style.display = 'flex';
            adminPasswordInput.value = '';
            adminPasswordInput.focus();
        });

        closeModalBtn.addEventListener('click', () => {
            loginModal.style.display = 'none';
        });

        verifyPasswordBtn.addEventListener('click', () => {
            if (adminPasswordInput.value === ADMIN_PASSWORD) {
                isAdmin = true;
                sessionStorage.setItem('isVideoHubAdmin', 'true');
                loginModal.style.display = 'none';
                updateAdminUI();
                alert('অ্যাডমিন হিসেবে লগইন সফল হয়েছে!');
            } else {
                alert('ভুল পাসওয়ার্ড! আবার চেষ্টা করুন।');
            }
        });

        adminPasswordInput.addEventListener('keypress', (e) => {
            if (e.key === 'Enter') verifyPasswordBtn.click();
        });

        adminLogoutBtn.addEventListener('click', () => {
            isAdmin = false;
            sessionStorage.removeItem('isVideoHubAdmin');
            updateAdminUI();
            alert('লগআউট সম্পন্ন হয়েছে।');
        });

        // Firestore থেকে রিয়েল-টাইম ভিডিও লোড
        const q = query(collection(db, "videos"), orderBy("createdAt", "desc"));
        onSnapshot(q, (snapshot) => {
            allVideos = [];
            snapshot.forEach((docSnap) => {
                allVideos.push({ id: docSnap.id, ...docSnap.data() });
            });
            renderVideos();
        }, (error) => {
            console.error("ডেটা লোড ত্রুটি:", error);
            videoGrid.innerHTML = '<div class="empty-msg">⚠️ অনুগ্রহ করে কোডে আপনার সঠিক Firebase Config যুক্ত করুন।</div>';
        });

        // ভিডিও রেন্ডার ফাংশন
        function renderVideos() {
            const searchTerm = searchInput.value.toLowerCase();
            videoGrid.innerHTML = '';

            const filtered = allVideos.filter(v => {
                const matchCat = currentCategory === "সব" || v.category === currentCategory;
                const matchSearch = v.title.toLowerCase().includes(searchTerm);
                return matchCat && matchSearch;
            });

            if (filtered.length === 0) {
                videoGrid.innerHTML = '<div class="empty-msg">কোনো ভিডিও পাওয়া যায়নি।</div>';
                return;
            }

            filtered.forEach(video => {
                const card = document.createElement('div');
                card.className = 'video-card';
                
                // শুধুমাত্র অ্যাডমিন হলেই ডিলিট বাটন দেখাবে
                const deleteBtnHTML = isAdmin 
                    ? `<button class="delete-btn" onclick="removeVideo('${video.id}', '${video.storagePath}')" title="মুছে ফেলুন">🗑</button>` 
                    : '';

                card.innerHTML = `
                    <video controls preload="metadata">
                        <source src="${video.url}" type="video/mp4">
                    </video>
                    <div class="card-body">
                        <div>
                            <span class="badge">${video.category}</span>
                            <div class="video-title">${video.title}</div>
                            <div class="video-meta">সাইজ: ${video.size}</div>
                        </div>
                        <div class="card-actions">
                            <button class="download-btn" onclick="downloadFile('${video.url}', '${video.fileName}')">⬇ ডাউনলোড</button>
                            ${deleteBtnHTML}
                        </div>
                    </div>
                `;
                videoGrid.appendChild(card);
            });
        }

        // ভিডিও আপলোড ফাংশন
        uploadForm.addEventListener('submit', (e) => {
            e.preventDefault();
            if (!isAdmin) return alert("অনুমতি নেই! প্রথমে অ্যাডমিন লগইন করুন।");

            const title = document.getElementById('videoTitle').value;
            const category = document.getElementById('videoCategory').value;
            const file = document.getElementById('videoFile').files[0];

            if (!file) return;

            const fileSizeMB = (file.size / (1024 * 1024)).toFixed(2) + " MB";
            const storagePath = `videos/${Date.now()}_${file.name}`;
            const storageRef = ref(storage, storagePath);

            submitBtn.disabled = true;
            submitBtn.innerText = "আপলোড হচ্ছে...";
            progressContainer.style.display = "block";

            const uploadTask = uploadBytesResumable(storageRef, file);

            uploadTask.on('state_changed',
                (snapshot) => {
                    const progress = Math.round((snapshot.bytesTransferred / snapshot.totalBytes) * 100);
                    progressBar.style.width = progress + '%';
                    progressBar.innerText = progress + '%';
                },
                (error) => {
                    alert("আপলোড ব্যর্থ হয়েছে: " + error.message);
                    resetUploadUI();
                },
                async () => {
                    const downloadURL = await getDownloadURL(uploadTask.snapshot.ref);
                    
                    await addDoc(collection(db, "videos"), {
                        title: title,
                        category: category,
                        size: fileSizeMB,
                        url: downloadURL,
                        fileName: file.name,
                        storagePath: storagePath,
                        createdAt: serverTimestamp()
                    });

                    alert("ভিডিও সফলভাবে ক্লাউডে সেভ হয়েছে!");
                    uploadForm.reset();
                    resetUploadUI();
                }
            );
        });

        function resetUploadUI() {
            submitBtn.disabled = false;
            submitBtn.innerText = "ভিডিও আপলোড ও পাবলিশ করুন";
            progressContainer.style.display = "none";
            progressBar.style.width = "0%";
        }

        // সরাসরি ডাউনলোড ফাংশন
        window.downloadFile = async (url, fileName) => {
            try {
                const response = await fetch(url);
                const blob = await response.blob();
                const blobUrl = window.URL.createObjectURL(blob);
                const a = document.createElement('a');
                a.style.display = 'none';
                a.href = blobUrl;
                a.download = fileName || 'video.mp4';
                document.body.appendChild(a);
                a.click();
                window.URL.revokeObjectURL(blobUrl);
            } catch (err) {
                window.open(url, '_blank');
            }
        };

        // ভিডিও ডিলিট ফাংশন
        window.removeVideo = async (docId, storagePath) => {
            if (!isAdmin) return;
            if (!confirm("আপনি কি নিশ্চিতভাবে ক্লাউড থেকে এই ভিডিওটি মুছে ফেলতে চান?")) return;
            try {
                if (storagePath) {
                    const fileRef = ref(storage, storagePath);
                    await deleteObject(fileRef);
                }
                await deleteDoc(doc(db, "videos", docId));
                alert("ভিডিওটি মুছে ফেলা হয়েছে।");
            } catch (error) {
                alert("মুছতে সমস্যা হয়েছে: " + error.message);
            }
        };

        // ক্যাটাগরি ফিল্টার ও সার্চ
        catButtons.forEach(btn => {
            btn.addEventListener('click', () => {
                catButtons.forEach(b => b.classList.remove('active'));
                btn.classList.add('active');
                currentCategory = btn.getAttribute('data-cat');
                renderVideos();
            });
        });

        searchInput.addEventListener('input', renderVideos);

        // প্রাথমিক UI সেটআপ
        updateAdminUI();
    </script>

</body>
</html>
