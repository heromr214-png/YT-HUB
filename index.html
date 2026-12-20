<!DOCTYPE html>
<html lang="hi">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>YouTube Clone - Watch Page</title>
  <style>
    * { box-sizing: border-box; margin: 0; padding: 0; font-family: Roboto, Arial, sans-serif; }
    body { background: #0f0f0f; color: #f1f1f1; }

    /* Header */
    header {
      position: sticky; top: 0; z-index: 20;
      background: rgba(15, 15, 15, 0.95); backdrop-filter: blur(8px);
      display: flex; align-items: center; justify-content: space-between; gap: 16px;
      padding: 10px 16px; border-bottom: 1px solid #272727;
    }
    .brand { display: flex; align-items: center; gap: 8px; font-weight: 700; font-size: 18px; cursor: pointer; }
    .brand-icon { background: #ff0033; color: #fff; padding: 3px 8px; border-radius: 6px; font-size: 13px; }
    .search-box { display: flex; flex: 1; max-width: 540px; }
    .search-box input {
      width: 100%; padding: 8px 14px; background: #121212;
      border: 1px solid #303030; border-right: none; border-radius: 20px 0 0 20px;
      color: #fff; outline: none; font-size: 14px;
    }
    .search-box button {
      padding: 8px 18px; background: #272727; border: 1px solid #303030;
      border-radius: 0 20px 20px 0; color: #fff; cursor: pointer;
    }

    /* Chips */
    .chips { display: flex; gap: 10px; padding: 12px 16px; overflow-x: auto; border-bottom: 1px solid #222; }
    .chips::-webkit-scrollbar { display: none; }
    .chip { background: #272727; color: #f1f1f1; border: none; padding: 7px 14px; border-radius: 8px; font-size: 13px; cursor: pointer; white-space: nowrap; }
    .chip.active { background: #f1f1f1; color: #0f0f0f; font-weight: 600; }

    /* Home Grid */
    .grid { display: grid; grid-template-columns: repeat(auto-fill, minmax(270px, 1fr)); gap: 18px; padding: 18px 16px; }
    .card { cursor: pointer; }
    .thumb-wrap { position: relative; border-radius: 12px; overflow: hidden; background: #202020; aspect-ratio: 16 / 9; }
    .thumb-wrap img { width: 100%; height: 100%; object-fit: cover; display: block; }
    .duration { position: absolute; right: 8px; bottom: 8px; background: rgba(0,0,0,0.85); padding: 2px 6px; border-radius: 4px; font-size: 12px; }
    .meta { display: flex; gap: 12px; margin-top: 10px; }
    .avatar { width: 36px; height: 36px; border-radius: 50%; object-fit: cover; flex-shrink: 0; }
    .title { font-size: 14px; font-weight: 600; line-height: 1.35; margin-bottom: 4px; }
    .sub { font-size: 12px; color: #aaa; }

    /* Watch Page Layout */
    #watchView { display: none; padding: 18px 16px; max-width: 1300px; margin: 0 auto; }
    .watch-layout { display: grid; grid-template-columns: 1fr 340px; gap: 24px; }
    @media (max-width: 900px) { .watch-layout { grid-template-columns: 1fr; } }

    .back-btn {
      background: #272727; color: #fff; border: none; padding: 6px 14px;
      border-radius: 20px; cursor: pointer; margin-bottom: 12px; font-size: 13px;
    }
    .player-box {
      position: relative; width: 100%; aspect-ratio: 16 / 9;
      background: #000; border-radius: 12px; overflow: hidden;
    }
    .player-box img { width: 100%; height: 100%; object-fit: cover; opacity: 0.75; }
    .play-overlay {
      position: absolute; inset: 0; display: flex; flex-direction: column;
      justify-content: center; align-items: center; gap: 8px;
      background: rgba(0,0,0,0.35); cursor: pointer;
    }
    .play-circle {
      width: 64px; height: 64px; border-radius: 50%;
      background: #ff0033; color: #fff; display: flex; align-items: center; justify-content: center;
      font-size: 24px; padding-left: 4px;
    }
    .watch-title { font-size: 20px; font-weight: 700; margin: 14px 0 10px; }
    .watch-bar {
      display: flex; flex-wrap: wrap; justify-content: space-between; align-items: center;
      gap: 12px; padding-bottom: 14px; border-bottom: 1px solid #272727;
    }
    .channel-info { display: flex; align-items: center; gap: 12px; }
    .sub-btn {
      background: #f1f1f1; color: #0f0f0f; border: none; padding: 8px 16px;
      border-radius: 20px; font-weight: 600; cursor: pointer; font-size: 13px;
    }
    .sub-btn.subscribed { background: #272727; color: #fff; }
    .action-btns { display: flex; gap: 8px; }
    .pill-btn {
      background: #272727; color: #fff; border: none; padding: 8px 14px;
      border-radius: 20px; cursor: pointer; font-size: 13px; display: flex; align-items: center; gap: 6px;
    }
    .pill-btn.active { background: #3ea6ff; color: #0f0f0f; font-weight: 600; }

    .desc-box {
      background: #272727; border-radius: 12px; padding: 12px 14px;
      margin: 14px 0; font-size: 13px; line-height: 1.5;
    }

    /* Comments */
    .comments-section { margin-top: 20px; }
    .comments-section h3 { font-size: 16px; margin-bottom: 14px; }
    .comment-form { display: flex; gap: 10px; margin-bottom: 20px; }
    .comment-form input {
      flex: 1; background: transparent; border: none; border-bottom: 1px solid #3f3f3f;
      color: #fff; padding: 6px 0; outline: none; font-size: 14px;
    }
    .comment-form input:focus { border-color: #fff; }
    .comment-form button {
      background: #3ea6ff; color: #0f0f0f; border: none; padding: 8px 16px;
      border-radius: 20px; font-weight: 600; cursor: pointer; font-size: 13px;
    }
    .comment-item { display: flex; gap: 12px; margin-bottom: 16px; }
    .comment-item .user { font-size: 13px; font-weight: 600; margin-bottom: 3px; }
    .comment-item .user span { font-weight: 400; color: #aaa; font-size: 11px; margin-left: 6px; }
    .comment-item .text { font-size: 13px; line-height: 1.4; }

    /* Suggested Sidebar */
    .suggested-list { display: flex; flex-direction: column; gap: 12px; }
    .sug-card { display: flex; gap: 10px; cursor: pointer; }
    .sug-card .thumb-wrap { width: 150px; flex-shrink: 0; }
    .sug-card .title { font-size: 13px; }
  </style>
</head>
<body>
  <header>
    <div class="brand" onclick="showHome()">
      <span class="brand-icon">▶</span>
      <span>YouTube</span>
    </div>
    <div class="search-box">
      <input id="searchInput" type="text" placeholder="खोजें..." />
      <button id="searchBtn">🔍</button>
    </div>
  </header>

  <!-- HOME VIEW -->
  <div id="homeView">
    <div class="chips" id="chips"></div>
    <main class="grid" id="grid"></main>
  </div>

  <!-- WATCH VIEW -->
  <div id="watchView">
    <button class="back-btn" onclick="showHome()">← वापस होम पर जाएँ</button>
    <div class="watch-layout">
      <div>
        <div class="player-box">
          <img id="watchThumb" src="" alt="Video Preview" />
          <div class="play-overlay" onclick="alert('Demo mode: यहाँ असली वीडियो स्ट्रीम प्ले होगा।')">
            <div class="play-circle">▶</div>
            <span style="font-size:13px;background:rgba(0,0,0,0.6);padding:4px 10px;border-radius:6px;">चलाने के लिए क्लिक करें</span>
          </div>
        </div>
        <h1 class="watch-title" id="watchTitle"></h1>
        <div class="watch-bar">
          <div class="channel-info">
            <img class="avatar" id="watchAvatar" src="" alt="Channel" />
            <div>
              <div style="font-weight:600;font-size:14px;" id="watchChannel"></div>
              <div class="sub" id="watchSubs">1.2M सब्सक्राइबर्स</div>
            </div>
            <button class="sub-btn" id="subBtn" onclick="toggleSub()">सब्सक्राइब करें</button>
          </div>
          <div class="action-btns">
            <button class="pill-btn" id="likeBtn" onclick="toggleLike()">👍 <span id="likeCount">0</span></button>
            <button class="pill-btn" id="dislikeBtn" onclick="toggleDislike()">👎</button>
            <button class="pill-btn" onclick="alert('लिंक कॉपी हो गया! (Demo)')">↗ शेयर</button>
          </div>
        </div>
        <div class="desc-box" id="watchDesc"></div>

        <!-- Comments -->
        <div class="comments-section">
          <h3 id="commentHeader">कमेंट्स</h3>
          <form class="comment-form" onsubmit="addComment(event)">
            <input id="commentInput" type="text" placeholder="अपना कमेंट लिखें..." required />
            <button type="submit">पोस्ट करें</button>
          </form>
          <div id="commentsList"></div>
        </div>
      </div>

      <!-- Suggested Videos -->
      <aside>
        <h3 style="font-size:15px;margin-bottom:12px;">अगले वीडियो</h3>
        <div class="suggested-list" id="suggestedList"></div>
      </aside>
    </div>
  </div>

  <script>
    const categories = ["सभी", "संगीत", "गेमिंग", "टेक", "शॉर्ट्स", "लाइव"];
    const videos = [
      {
        id: 1, title: "नया गाना — रोशन है हर कोना (Official Audio)", channel: "MR.INDIAN X2A",
        views: "120K व्यूज़", time: "2 दिन पहले", dur: "3:42", cat: "संगीत", likes: 4820,
        desc: "ऑफिशियल ऑडियो ट्रैक — 'रोशन है हर कोना'। वीडियो को लाइक और चैनल को सब्सक्राइब करना न भूलें!",
        img: "https://picsum.photos/640/360?sig=11", av: "https://picsum.photos/80?sig=101",
        comments: [{ user: "rohit_k", time: "1 दिन पहले", text: "भाई बहुत बढ़िया गाना है! 🔥" }]
      },
      {
        id: 2, title: "3D Battle Royale Lobby UI Prototype Walkthrough", channel: "Indie Dev Lab",
        views: "48K व्यूज़", time: "1 हफ़्ता पहले", dur: "14:18", cat: "गेमिंग", likes: 1930,
        desc: "इस वीडियो में हम देखेंगे कि ब्राउज़र में 3D स्टाइल गेम लॉबी और प्रोफ़ाइल मेनू कैसे डिज़ाइन किया गया है।",
        img: "https://picsum.photos/640/360?sig=12", av: "https://picsum.photos/80?sig=102",
        comments: [{ user: "gamer_x", time: "3 दिन पहले", text: "UI डिज़ाइन एकदम क्लीन है!" }]
      },
      {
        id: 3, title: "HTML CSS JS se Responsive Grid Kaise Banayein", channel: "Code Hindi",
        views: "92K व्यूज़", time: "3 हफ़्ते पहले", dur: "19:05", cat: "टेक", likes: 3150,
        desc: "CSS Grid और Flexbox की मदद से मोबाइल और डेस्कटॉप दोनों के लिए रेस्पॉन्सिव लेआउट बनाने का आसान तरीका।",
        img: "https://picsum.photos/640/360?sig=13", av: "https://picsum.photos/80?sig=103",
        comments: []
      },
      {
        id: 4, title: "2D Boxing Game — Admin Panel & Badges Demo", channel: "Arcade Studio",
        views: "31K व्यूज़", time: "4 दिन पहले", dur: "0:58", cat: "शॉर्ट्स", likes: 890,
        desc: "2D बॉक्सिंग गेम में कस्टम प्लेयर बैज और रिवॉर्ड पैनल का क्विक डेमो।",
        img: "https://picsum.photos/640/360?sig=14", av: "https://picsum.photos/80?sig=104",
        comments: []
      }
    ];

    let activeCat = "सभी";
    let currentVideo = null;
    let liked = false, disliked = false, subscribed = false;

    const chipsEl = document.getElementById("chips");
    const gridEl = document.getElementById("grid");
    const searchInput = document.getElementById("searchInput");

    function renderChips() {
      chipsEl.innerHTML = categories.map(c =>
        `<button class="chip ${c === activeCat ? "active" : ""}" onclick="selectCat('${c}')">${c}</button>`
      ).join("");
    }
    function selectCat(cat) { activeCat = cat; renderChips(); renderVideos(); }

    function renderVideos() {
      const q = searchInput.value.trim().toLowerCase();
      const filtered = videos.filter(v =>
        (activeCat === "सभी" || v.cat === activeCat) &&
        (!q || v.title.toLowerCase().includes(q) || v.channel.toLowerCase().includes(q))
      );
      gridEl.innerHTML = filtered.map(v => `
        <article class="card" onclick="openWatch(${v.id})">
          <div class="thumb-wrap">
            <img src="${v.img}" alt="${v.title}">
            <span class="duration">${v.dur}</span>
          </div>
          <div class="meta">
            <img class="avatar" src="${v.av}" alt="${v.channel}">
            <div>
              <div class="title">${v.title}</div>
              <div class="sub">${v.channel} • ${v.views} • ${v.time}</div>
            </div>
          </div>
        </article>
      `).join("") || `<p style="color:#aaa;">कोई वीडियो नहीं मिला।</p>`;
    }

    function openWatch(id) {
      currentVideo = videos.find(v => v.id === id);
      if (!currentVideo) return;
      liked = false; disliked = false; subscribed = false;

      document.getElementById("homeView").style.display = "none";
      document.getElementById("watchView").style.display = "block";
      document.getElementById("watchThumb").src = currentVideo.img;
      document.getElementById("watchTitle").textContent = currentVideo.title;
      document.getElementById("watchAvatar").src = currentVideo.av;
      document.getElementById("watchChannel").textContent = currentVideo.channel;
      document.getElementById("watchDesc").innerHTML = `<strong>${currentVideo.views} • ${currentVideo.time}</strong><br>${currentVideo.desc}`;

      updateActionButtons();
      renderComments();
      renderSuggested();
      window.scrollTo(0, 0);
    }

    function showHome() {
      document.getElementById("watchView").style.display = "none";
      document.getElementById("homeView").style.display = "block";
    }

    function updateActionButtons() {
      const likeBtn = document.getElementById("likeBtn");
      const dislikeBtn = document.getElementById("dislikeBtn");
      const subBtn = document.getElementById("subBtn");
      document.getElementById("likeCount").textContent = currentVideo.likes + (liked ? 1 : 0);
      likeBtn.classList.toggle("active", liked);
      dislikeBtn.classList.toggle("active", disliked);
      subBtn.textContent = subscribed ? "सब्सक्राइब किया गया" : "सब्सक्राइब करें";
      subBtn.classList.toggle("subscribed", subscribed);
    }

    function toggleLike() { liked = !liked; if (liked) disliked = false; updateActionButtons(); }
    function toggleDislike() { disliked = !disliked; if (disliked) liked = false; updateActionButtons(); }
    function toggleSub() { subscribed = !subscribed; updateActionButtons(); }

    function renderComments() {
      const list = document.getElementById("commentsList");
      document.getElementById("commentHeader").textContent = `${currentVideo.comments.length} कमेंट्स`;
      list.innerHTML = currentVideo.comments.map(c => `
        <div class="comment-item">
          <img class="avatar" src="https://picsum.photos/80?sig=${c.user}" alt="${c.user}">
          <div>
            <div class="user">@${c.user} <span>${c.time}</span></div>
            <div class="text">${c.text}</div>
          </div>
        </div>
      `).join("") || `<p class="sub">अभी कोई कमेंट नहीं है। पहला कमेंट आप करें!</p>`;
    }

    function addComment(e) {
      e.preventDefault();
      const input = document.getElementById("commentInput");
      const text = input.value.trim();
      if (!text) return;
      currentVideo.comments.unshift({ user: "aap", time: "अभी-अभी", text });
      input.value = "";
      renderComments();
    }

    function renderSuggested() {
      const sugEl = document.getElementById("suggestedList");
      sugEl.innerHTML = videos.filter(v => v.id !== currentVideo.id).map(v => `
        <div class="sug-card" onclick="openWatch(${v.id})">
          <div class="thumb-wrap">
            <img src="${v.img}" alt="${v.title}">
            <span class="duration">${v.dur}</span>
          </div>
          <div>
            <div class="title">${v.title}</div>
            <div class="sub">${v.channel}</div>
            <div class="sub">${v.views}</div>
          </div>
        </div>
      `).join("");
    }

    document.getElementById("searchBtn").onclick = () => { showHome(); renderVideos(); };
    searchInput.addEventListener("input", () => { if (document.getElementById("homeView").style.display !== "none") renderVideos(); });

    renderChips();
    renderVideos();
  </script>
</body>
</html>
