# uchicago-reform-game
<!DOCTYPE html>
<html lang="zh-CN">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>芝加哥大学改革模拟 - 修复版</title>
    <style>
        :root {
            --color-primary: #800000; /* 芝加哥大学红 */
            --color-secondary: #D6D6CE;
            --color-accent: #FFDAC1;
            --color-text: #333333;
            --color-bg: #F5F5F5;
            --color-card: #E5E5E5;
            --color-highlight: #C7CEEA;
            --color-danger: #FF6B6B;
            --color-success: #4CAF50;
            --color-warning: #FF9800;
        }
        
        body {
            font-family: 'Georgia', serif;
            background-color: var(--color-bg);
            color: var(--color-text);
            margin: 0;
            padding: 20px;
            line-height: 1.6;
            background-image: url('data:image/svg+xml;utf8,<svg xmlns="http://www.w3.org/2000/svg" width="100" height="100" viewBox="0 0 100 100"><rect width="100" height="100" fill="%23F5F5F5"/><path d="M0,0 L100,100 M100,0 L0,100" stroke="%23E5E5E5" stroke-width="1"/></svg>');
        }
        
        .container {
            max-width: 900px;
            margin: 0 auto;
            background-color: white;
            border-radius: 15px;
            padding: 25px;
            box-shadow: 0 10px 30px rgba(0,0,0,0.15);
            border: 3px solid var(--color-primary);
            position: relative;
            overflow: hidden;
        }
        
        .container::before {
            content: "";
            position: absolute;
            top: 0;
            left: 0;
            right: 0;
            height: 5px;
            background: linear-gradient(90deg, var(--color-primary), var(--color-accent), var(--color-primary));
        }
        
        header {
            text-align: center;
            margin-bottom: 30px;
            padding-bottom: 20px;
            border-bottom: 2px dashed var(--color-primary);
            position: relative;
        }
        
        h1 {
            color: var(--color-primary);
            font-size: 2.8rem;
            margin-bottom: 10px;
            text-shadow: 2px 2px 4px rgba(0,0,0,0.1);
            position: relative;
            display: inline-block;
        }
        
        h1::after {
            content: "🎓";
            position: absolute;
            right: -40px;
            top: 0;
            font-size: 2rem;
        }
        
        .subtitle {
            color: var(--color-text);
            font-size: 1.2rem;
            font-style: italic;
            background-color: var(--color-accent);
            display: inline-block;
            padding: 5px 15px;
            border-radius: 20px;
            margin-top: 10px;
        }
        
        .period-counter {
            text-align: center;
            margin: 20px 0;
            font-weight: bold;
            color: var(--color-primary);
            background-color: var(--color-secondary);
            padding: 10px;
            border-radius: 10px;
            font-size: 1.2rem;
            border: 1px solid var(--color-primary);
        }
        
        .resources {
            display: flex;
            justify-content: space-around;
            margin: 20px 0;
            text-align: center;
            gap: 15px;
        }
        
        .resource {
            background-color: var(--color-card);
            padding: 15px;
            border-radius: 10px;
            min-width: 100px;
            border: 2px solid var(--color-secondary);
            flex: 1;
            transition: all 0.3s;
            box-shadow: 0 3px 6px rgba(0,0,0,0.1);
        }
        
        .resource:hover {
            transform: translateY(-5px);
            box-shadow: 0 8px 15px rgba(0,0,0,0.1);
        }
        
        .resource-value {
            font-size: 1.8rem;
            font-weight: bold;
            color: var(--color-primary);
            transition: all 0.3s;
            position: relative;
        }
        
        .resource-value.danger {
            color: var(--color-danger);
            animation: pulse 1s infinite;
        }
        
        .resource-value.success {
            color: var(--color-success);
        }
        
        .resource-value.warning {
            color: var(--color-warning);
        }
        
        @keyframes pulse {
            0% { transform: scale(1); }
            50% { transform: scale(1.1); }
            100% { transform: scale(1); }
        }
        
        .game-area {
            display: grid;
            grid-template-columns: 1fr 2fr;
            gap: 25px;
            margin-bottom: 30px;
        }
        
        .university-stats {
            background-color: var(--color-card);
            padding: 20px;
            border-radius: 10px;
            border: 2px solid var(--color-secondary);
            box-shadow: 0 5px 15px rgba(0,0,0,0.05);
        }
        
        .stat-bar {
            height: 25px;
            background-color: var(--color-secondary);
            border-radius: 10px;
            margin-bottom: 20px;
            overflow: hidden;
            position: relative;
            box-shadow: inset 0 2px 4px rgba(0,0,0,0.1);
        }
        
        .stat-fill {
            height: 100%;
            background-color: var(--color-primary);
            transition: width 0.5s ease-in-out;
            position: relative;
        }
        
        .stat-fill::after {
            content: "";
            position: absolute;
            top: 0;
            left: 0;
            right: 0;
            bottom: 0;
            background: linear-gradient(90deg, transparent, rgba(255,255,255,0.3), transparent);
            animation: shimmer 2s infinite;
        }
        
        @keyframes shimmer {
            0% { transform: translateX(-100%); }
            100% { transform: translateX(100%); }
        }
        
        .stat-fill.danger {
            background-color: var(--color-danger);
        }
        
        .stat-fill.success {
            background-color: var(--color-success);
        }
        
        .stat-fill.warning {
            background-color: var(--color-warning);
        }
        
        .reforms {
            background-color: var(--color-accent);
            padding: 20px;
            border-radius: 10px;
            border: 2px solid var(--color-secondary);
            box-shadow: 0 5px 15px rgba(0,0,0,0.05);
        }
        
        .reform {
            background-color: white;
            padding: 18px;
            margin-bottom: 15px;
            border-radius: 10px;
            cursor: pointer;
            transition: all 0.3s;
            border-left: 6px solid var(--color-highlight);
            box-shadow: 0 3px 6px rgba(0,0,0,0.1);
            position: relative;
            overflow: hidden;
        }
        
        .reform::before {
            content: "";
            position: absolute;
            top: 0;
            left: -100%;
            width: 100%;
            height: 100%;
            background: linear-gradient(90deg, transparent, rgba(255,255,255,0.4), transparent);
            transition: left 0.5s;
        }
        
        .reform:hover {
            transform: translateY(-5px);
            box-shadow: 0 8px 15px rgba(0,0,0,0.1);
        }
        
        .reform:hover::before {
            left: 100%;
        }
        
        .reform:active {
            transform: translateY(0);
        }
        
        .reform.disabled {
            opacity: 0.5;
            cursor: not-allowed;
            border-left-color: #ccc;
        }
        
        .reform h3 {
            margin-top: 0;
            display: flex;
            align-items: center;
            gap: 10px;
        }
        
        .cost, .effect {
            font-size: 0.9rem;
            margin: 5px 0;
            padding: 3px 8px;
            border-radius: 5px;
            display: inline-block;
        }
        
        .cost {
            background-color: var(--color-danger);
            color: white;
        }
        
        .effect {
            background-color: var(--color-success);
            color: white;
        }
        
        .modal {
            display: none;
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            background-color: rgba(0,0,0,0.7);
            z-index: 100;
            justify-content: center;
            align-items: center;
            animation: fadeIn 0.3s;
        }
        
        @keyframes fadeIn {
            from { opacity: 0; }
            to { opacity: 1; }
        }
        
        .modal-content {
            background-color: white;
            padding: 30px;
            border-radius: 15px;
            max-width: 500px;
            width: 90%;
            max-height: 80vh;
            overflow-y: auto;
            box-shadow: 0 10px 30px rgba(0,0,0,0.3);
            border: 3px solid var(--color-primary);
            animation: slideIn 0.3s;
            position: relative;
        }
        
        @keyframes slideIn {
            from { transform: translateY(-50px); opacity: 0; }
            to { transform: translateY(0); opacity: 1; }
        }
        
        .ending-modal {
            background-color: var(--color-highlight);
            text-align: center;
        }
        
        .ending-title {
            color: var(--color-primary);
            font-size: 2rem;
            margin-bottom: 20px;
            text-shadow: 1px 1px 2px rgba(0,0,0,0.1);
        }
        
        .ending-description {
            margin-bottom: 20px;
            line-height: 1.6;
            font-size: 1.1rem;
        }
        
        .ending-quote {
            font-style: italic;
            color: var(--color-text);
            border-left: 3px solid var(--color-primary);
            padding-left: 15px;
            margin: 20px 0;
        }
        
        button {
            background-color: var(--color-primary);
            color: white;
            border: none;
            padding: 12px 25px;
            border-radius: 8px;
            cursor: pointer;
            font-size: 1.1rem;
            transition: all 0.3s;
            font-weight: bold;
            box-shadow: 0 4px 6px rgba(0,0,0,0.1);
        }
        
        button:hover {
            background-color: #990000;
            transform: translateY(-3px);
            box-shadow: 0 7px 10px rgba(0,0,0,0.15);
        }
        
        button:active {
            transform: translateY(0);
            box-shadow: 0 2px 4px rgba(0,0,0,0.1);
        }
        
        .close-modal {
            position: absolute;
            top: 15px;
            right: 15px;
            font-size: 1.5rem;
            cursor: pointer;
            color: var(--color-primary);
            background: none;
            border: none;
            width: 30px;
            height: 30px;
            display: flex;
            align-items: center;
            justify-content: center;
            border-radius: 50%;
            transition: all 0.3s;
        }
        
        .close-modal:hover {
            background-color: var(--color-primary);
            color: white;
        }
        
        .change-indicator {
            position: absolute;
            font-size: 1rem;
            font-weight: bold;
            animation: floatUp 1s ease-out forwards;
            z-index: 10;
            pointer-events: none;
            text-shadow: 1px 1px 2px rgba(0,0,0,0.5);
        }
        
        @keyframes floatUp {
            0% { opacity: 1; transform: translateY(0); }
            100% { opacity: 0; transform: translateY(-30px); }
        }
        
        .stats-summary {
            background-color: var(--color-accent);
            padding: 15px;
            border-radius: 8px;
            margin-top: 20px;
            border: 1px dashed var(--color-primary);
        }
        
        .summary-item {
            display: flex;
            justify-content: space-between;
            margin-bottom: 8px;
            padding: 3px 0;
            border-bottom: 1px dotted #ccc;
        }
        
        .change-value {
            font-weight: bold;
        }
        
        .change-value.positive {
            color: var(--color-success);
        }
        
        .change-value.negative {
            color: var(--color-danger);
        }
        
        .quote-box {
            margin-top: 20px;
            padding: 15px;
            background-color: var(--color-highlight);
            border-radius: 8px;
            font-style: italic;
            border-left: 4px solid var(--color-primary);
            position: relative;
        }
        
        .quote-box::before {
            content: "“";
            font-size: 3rem;
            color: var(--color-primary);
            position: absolute;
            top: -10px;
            left: 10px;
            opacity: 0.3;
        }
        
        .reforms-header {
            display: flex;
            justify-content: space-between;
            align-items: center;
            margin-bottom: 15px;
        }
        
        .reforms-count {
            background-color: var(--color-primary);
            color: white;
            padding: 5px 10px;
            border-radius: 20px;
            font-size: 0.9rem;
        }
        
        @media (max-width: 768px) {
            .game-area {
                grid-template-columns: 1fr;
            }
            
            .resources {
                flex-direction: column;
            }
            
            h1 {
                font-size: 2.2rem;
            }
        }
        
        .fun-fact {
            font-size: 0.9rem;
            color: #666;
            margin-top: 5px;
            font-style: italic;
        }
        
        .emoji {
            font-size: 1.2rem;
            margin-right: 5px;
        }
    </style>
</head>
<body>
    <div class="container">
        <header>
            <h1>芝加哥大学改革模拟</h1>
            <p class="subtitle">1929-1945：赫钦斯的伟大实验（幽默版）</p>
        </header>
        
        <div class="period-counter">
            <span class="emoji">⏳</span>第 <span id="period">1</span> 周期 (1929-1931)
        </div>
        
        <div class="resources">
            <div class="resource">
                <div>🎓 学术声望</div>
                <div class="resource-value" id="prestige">50</div>
                <div class="fun-fact">校友们会不会以你为荣？</div>
            </div>
            <div class="resource">
                <div>🤝 改革支持</div>
                <div class="resource-value" id="support">30</div>
                <div class="fun-fact">董事会还没把你赶走？奇迹！</div>
            </div>
            <div class="resource">
                <div>💰 可用资源</div>
                <div class="resource-value" id="resources">40</div>
                <div class="fun-fact">钱不是万能的，但没钱是万万不能的</div>
            </div>
        </div>
        
        <div class="game-area">
        <div class="university-stats">
            <h2>🏛️ 大学现状</h2>
            <div>
                <h3>📚 通识教育 <span id="general-value">30</span>%</h3>
                <div class="stat-bar">
                    <div class="stat-fill" id="general-bar" style="width: 30%;"></div>
                </div>
            </div>
            <div>
                <h3>📖 经典阅读 <span id="classics-value">20</span>%</h3>
                <div class="stat-bar">
                    <div class="stat-fill" id="classics-bar" style="width: 20%;"></div>
                </div>
            </div>
            <div>
                <h3>👨‍🏫 教师支持 <span id="faculty-value">40</span>%</h3>
                <div class="stat-bar">
                    <div class="stat-fill" id="faculty-bar" style="width: 40%;"></div>
                </div>
            </div>
            <div>
                <h3>👨‍🎓 学生满意度 <span id="student-value">50</span>%</h3>
                <div class="stat-bar">
                    <div class="stat-fill" id="student-bar" style="width: 50%;"></div>
                </div>
            </div>
                
                <div class="stats-summary" id="stats-summary" style="display: none;">
                    <h4>📈 本周期变化</h4>
                    <div id="summary-content"></div>
                </div>
                
                <div class="quote-box" id="quote">
                    "大学应该是思想的家园，而不是职业训练所。虽然好工作还是要找的..." — 赫钦斯
                </div>
            </div>
            
            <div class="reforms" id="reforms">
                <div class="reforms-header">
                    <h2>🛠️ 本周期改革</h2>
                    <div class="reforms-count">已实施: <span id="reforms-count">0</span></div>
                </div>
                <div class="reform" onclick="performReform('core')">
                    <h3>📚 建立核心课程</h3>
                    <div class="cost">消耗: 10资源</div>
                    <div class="effect">效果: 通识+15，经典+10，教师支持-5</div>
                    <div class="fun-fact">"让学生学点没用的东西，比如思考！"</div>
                </div>
                <div class="reform" onclick="performReform('great-books')">
                    <h3>📖 启动名著计划</h3>
                    <div class="cost">消耗: 15资源</div>
                    <div class="effect">效果: 经典+20，学术+10，学生满意度-5</div>
                    <div class="fun-fact">"柏拉图能帮学生找到工作吗？不能！但能让他们优雅地失业"</div>
                </div>
                <div class="reform" onclick="performReform('faculty')">
                    <h3>👨‍🏫 争取教师支持</h3>
                    <div class="cost">消耗: 5资源</div>
                    <div class="effect">效果: 教师支持+15，支持+5</div>
                    <div class="fun-fact">"请教授们喝咖啡，听他们抱怨30分钟，然后假装同意"</div>
                </div>
                <div class="reform" onclick="performReform('student')">
                    <h3>👨‍🎓 改善学生体验</h3>
                    <div class="cost">消耗: 8资源</div>
                    <div class="effect">效果: 学生满意度+20，支持+5</div>
                    <div class="fun-fact">"加点披萨和汽水，他们就会忘记自己在学没用的东西"</div>
                </div>
                <div class="reform" onclick="performReform('fundraise')">
                    <h3>💰 筹集资金</h3>
                    <div class="cost">消耗: 0资源</div>
                    <div class="effect">效果: 资源+15，学术-5</div>
                    <div class="fun-fact">"告诉校友：捐钱能让他们的孩子学会优雅地赔钱"</div>
                </div>
                
                <button onclick="endPeriod()" style="width: 100%; margin-top: 20px;">
                    <span class="emoji">⏳</span>结束本周期
                </button>
            </div>
        </div>
    </div>
    
    <div class="modal" id="event-modal">
        <div class="modal-content">
            <button class="close-modal" onclick="closeModal()">×</button>
            <h2 id="event-title">事件发生</h2>
            <p id="event-description"></p>
            <button onclick="closeModal()">继续</button>
        </div>
    </div>
    
    <div class="modal" id="ending-modal">
        <div class="modal-content ending-modal">
            <button class="close-modal" onclick="closeModal()">×</button>
            <h2 class="ending-title" id="ending-title">历史结局</h2>
            <p class="ending-description" id="ending-description"></p>
            <p class="ending-quote" id="ending-quote"></p>
            <button onclick="location.reload()" style="margin-top: 20px;">重新开始</button>
        </div>
    </div>
    
    <script>
        // 游戏状态
        const gameState = {
            period: 1,
            year: 1929,
            prestige: 50,
            support: 30,
            resources: 40,
            stats: {
                general: 30,
                classics: 20,
                faculty: 40,
                student: 50
            },
            periodStartState: {},
            reformsImplemented: [],
            reformsThisPeriod: 0,
            quotes: [
                "大学不是职业培训所！但毕业找不到工作别来找我啊！",
                "经典为什么重要？因为古人已经把能犯的错都犯过了！",
                "自主学习是什么？就是没人管你，你还得学！",
                "教育不是让你找个好工作，是让你成为更好的人！虽然好工作还是要找的...",
                "我的改革方案就像《理想国》——理想很丰满，现实很骨感！",
                "通识教育就像蔬菜——都知道对你好，但学生就是不爱吃！",
                "教授们反对改革？这说明我的方案触动到他们的舒适区了！",
                "学生抱怨课程太难？这说明他们终于开始思考了！",
                "董事会质疑我的改革？告诉他们我在写一本《如何假装懂教育》的书！",
                "经济困难？正好可以砍掉那些没用的职业培训课程！",
                "我的目标是培养思想家，不是培养会考试的机器！",
                "如果教育只是为就业服务，那大学和技校有什么区别？",
                "我宁愿学生毕业时带着满脑子问题，而不是满口袋证书！",
                "真正的教育应该让人坐立不安，而不是舒舒服服拿学分！",
                "如果我的改革失败了，至少我试过了——这比那些不敢改革的强！",
                "有人说我的方案太理想化？那说明他们想象力太贫乏！",
                "教育就像种树——你不能指望今天种下明天就结果！",
                "我改革不是为了讨好谁，是为了对得起'大学'这两个字！",
                "如果所有人都赞同我的改革，那说明我改得还不够彻底！",
                "大学校长最难的工作是什么？让教授们相信他们需要改变！"
            ],
            randomEvents: [
                {
                    title: "📉 股市崩盘",
                    description: "1929年经济危机爆发！\n\n你的筹款晚宴上，校友们都在讨论怎么卖股票还债...\n\n<span style='color: var(--color-danger);'>资源-10</span>",
                    effect: () => { 
                        gameState.resources = Math.max(0, gameState.resources - 10);
                        addIndicator("资源", -10, "resources");
                    }
                },
                {
                    title: "👨‍🏫 教授抗议",
                    description: "老教授们集体抗议！\n\n他们说你的改革会让他们珍藏30年的教案变成废纸...\n\n<span style='color: var(--color-danger);'>教师支持-10</span>",
                    effect: () => { 
                        gameState.stats.faculty = Math.max(0, gameState.stats.faculty - 10);
                        addIndicator("教师支持", -10, "faculty");
                    }
                },
                {
                    title: "👨‍🎓 学生罢课",
                    description: "学生抗议课程太难！\n\n他们举着牌子'我们要实用技能，不要柏拉图！'\n\n<span style='color: var(--color-danger);'>学生满意度-15</span>",
                    effect: () => { 
                        gameState.stats.student = Math.max(0, gameState.stats.student - 15);
                        addIndicator("学生满意", -15, "student");
                    }
                },
                {
                    title: "💰 意外捐赠",
                    description: "一位神秘校友捐赠！\n\n附言：'终于有人敢改革这个老古董大学了！'\n\n<span style='color: var(--color-success);'>资源+20</span>",
                    effect: () => { 
                        gameState.resources += 20;
                        addIndicator("资源", 20, "resources");
                    }
                },
                {
                    title: "📰 媒体热炒",
                    description: "《纽约时报》报道你的改革！\n\n标题：'这个校长想让学生都变成哲学家？'\n\n<span style='color: var(--color-success);'>声望+10</span>, <span style='color: var(--color-danger);'>教师支持-5</span>",
                    effect: () => { 
                        gameState.prestige += 10;
                        gameState.stats.faculty = Math.max(0, gameState.stats.faculty - 5);
                        addIndicator("声望", 10, "prestige");
                        addIndicator("教师支持", -5, "faculty");
                    }
                },
                {
                    title: "📚 教材乌龙",
                    description: "名著书单引发争议！\n\n有人发现你把《如何假装读过经典》也列进去了...\n\n<span style='color: var(--color-danger);'>经典阅读-5</span>",
                    effect: () => { 
                        gameState.stats.classics = Math.max(0, gameState.stats.classics - 5);
                        addIndicator("经典", -5, "classics");
                    }
                },
                {
                    title: "🌍 国际关注",
                    description: "欧洲学者慕名而来！\n\n他们说：'终于找到个不教炒股技巧的大学了！'\n\n<span style='color: var(--color-success);'>教师支持+10</span>",
                    effect: () => { 
                        gameState.stats.faculty += 10;
                        addIndicator("教师支持", 10, "faculty");
                    }
                },
                {
                    title: "🏛️ 董事会施压",
                    description: "董事会要求看成果！\n\n他们说：'我们投了这么多钱，至少让学生能找份工作吧？'\n\n<span style='color: var(--color-danger);'>支持-10</span>",
                    effect: () => { 
                        gameState.support = Math.max(0, gameState.support - 10);
                        addIndicator("支持", -10, "support");
                    }
                },
                {
                    title: "💡 教学突破",
                    description: "新教学方法奏效！\n\n学生居然开始主动讨论《理想国》而不是股票行情了！\n\n<span style='color: var(--color-success);'>通识+10</span>",
                    effect: () => { 
                        gameState.stats.general += 10;
                        addIndicator("通识", 10, "general");
                    }
                },
                {
                    title: "🔄 经济复苏",
                    description: "罗斯福新政见效！\n\n校友们终于有钱捐给学校了...就是要求别全花在买书上。\n\n<span style='color: var(--color-success);'>资源+15</span>",
                    effect: () => { 
                        gameState.resources += 15;
                        addIndicator("资源", 15, "resources");
                    }
                },
                {
                    title: "🎓 毕业生成功",
                    description: "首批改革生表现出色！\n\n虽然他们找不到工作，但能跟面试官聊三个小时苏格拉底...\n\n<span style='color: var(--color-success);'>声望+10</span>",
                    effect: () => { 
                        gameState.prestige += 10;
                        addIndicator("声望", 10, "prestige");
                    }
                },
                {
                    title: "⚔️ 战争影响",
                    description: "二战爆发！\n\n学生说：'学柏拉图能帮我们打纳粹吗？'\n\n<span style='color: var(--color-danger);'>学生满意度-10</span>",
                    effect: () => { 
                        gameState.stats.student = Math.max(0, gameState.stats.student - 10);
                        addIndicator("学生满意", -10, "student");
                    }
                },
                {
                    title: "🏛️ 政府关注",
                    description: "教育部派人调研！\n\n他们说：'有意思，但全国推广？还是算了吧...'\n\n<span style='color: var(--color-success);'>支持+5</span>",
                    effect: () => { 
                        gameState.support += 5;
                        addIndicator("支持", 5, "support");
                    }
                },
                {
                    title: "🤔 奇葩课程",
                    description: "你开了门'如何阅读'课！\n\n教授们吐槽：'大学生还需要学这个？'然后发现真的需要...\n\n<span style='color: var(--color-success);'>经典阅读+5</span>",
                    effect: () => { 
                        gameState.stats.classics += 5;
                        addIndicator("经典", 5, "classics");
                    }
                },
                {
                    title: "📸 校长专访",
                    description: "你上了《时代》封面！\n\n标题：'这个想让大学生都变哲学家的疯子！'\n\n<span style='color: var(--color-success);'>声望+15</span>, <span style='color: var(--color-danger);'>支持-5</span>",
                    effect: () => { 
                        gameState.prestige += 15;
                        gameState.support = Math.max(0, gameState.support - 5);
                        addIndicator("声望", 15, "prestige");
                        addIndicator("支持", -5, "support");
                    }
                }
            ],
            endings: [
                {
                    title: "🎓 教育革命",
                    condition: () => gameState.stats.general >= 80 && gameState.stats.classics >= 70,
                    description: "你成功建立了芝加哥学派的通识教育体系！\n\n虽然毕业生还是找不到工作，但他们能优雅地讨论失业问题...\n\n芝加哥大学从此以'思想家的摇篮'闻名于世！",
                    quote: "赫钦斯：'看吧，我早说过教育不是为了找工作！'"
                },
                {
                    title: "🌟 渐进改革",
                    condition: () => gameState.period === 8 && gameState.stats.general >= 50 && gameState.stats.classics >= 40,
                    description: "你实现了部分改革目标。\n\n现在芝加哥大学以'一半传统，一半创新，百分百混乱'闻名全美！\n\n学生们既学柏拉图又学股票分析，虽然都不太精通...",
                    quote: "赫钦斯：'改革就像煮青蛙——不能太快，不然他们会跳出去！'"
                },
                {
                    title: "💼 妥协方案",
                    condition: () => gameState.period === 8 && gameState.stats.faculty < 40 && gameState.support < 40,
                    description: "在各方压力下，你的改革变成了'通识教育lite版'。\n\n学生可以选修《柏拉图与股票分析》。\n\n至少书名里还有柏拉图，你安慰自己说...",
                    quote: "赫钦斯：'好吧，至少书名里还有柏拉图...'"
                },
                {
                    title: "📉 改革失败",
                    condition: () => gameState.period === 8 && gameState.stats.general < 30 && gameState.stats.classics < 30,
                    description: "你的改革彻底失败。\n\n离职那天，保安问你要不要顺便把那些没人读的经典也搬走...\n\n至少你试过了，虽然失败了，但姿势很优雅！",
                    quote: "赫钦斯：'有时候，时代还没准备好接受真理！'"
                },
                {
                    title: "💰 资源耗尽",
                    condition: () => gameState.resources <= 0 && gameState.period < 8,
                    description: "经济困难导致改革中止。\n\n你最后的演讲是：'至少我们证明了理想很贵...'\n\n校友们纷纷表示：'早告诉过你，哲学不能当饭吃！'",
                    quote: "赫钦斯：'没有钱，连苏格拉底都请不起！'"
                },
                {
                    title: "👨‍🎓 学生革命",
                    condition: () => gameState.stats.student <= 0 && gameState.period < 8,
                    description: "学生抗议迫使你辞职。\n\n他们高喊：'我们要学赚钱，不要学思考！'\n\n你离开时心想：'至少他们学会了抗议——这也是一种教育！'",
                    quote: "赫钦斯：'好吧，至少他们学会了抗议——这也是一种教育！'"
                },
                {
                    title: "👨‍🏫 教师叛乱",
                    condition: () => gameState.stats.faculty <= 0 && gameState.period < 8,
                    description: "全体教师投票罢免你！\n\n他们说：'我们要教书，不要被你改革！'\n\n你离开时带走了那本《如何假装懂教育》的手稿...",
                    quote: "赫钦斯：'有时候，教授们比学生更需要教育...'"
                },
                {
                    title: "🏛️ 失去支持",
                    condition: () => gameState.support <= 0 && gameState.period < 8,
                    description: "董事会一致决定中止你的改革！\n\n他们说：'我们需要的是校长，不是革命家！'\n\n你心想：'至少我试过了，虽然失败了...'",
                    quote: "赫钦斯：'看来董事会更需要读《理想国》...'"
                },
                {
                    title: "📰 声望扫地",
                    condition: () => gameState.prestige <= 0 && gameState.period < 8,
                    description: "学校声誉跌至谷底！\n\n报纸标题：'芝加哥大学变成哲学俱乐部？'\n\n你安慰自己：'真理往往在开始时被视为谬误...'",
                    quote: "赫钦斯：'真理往往在开始时被视为谬误...'"
                }
            ]
        };
        
        // 保存周期开始状态
        function savePeriodStart() {
            gameState.periodStartState = {
                prestige: gameState.prestige,
                support: gameState.support,
                resources: gameState.resources,
                stats: {...gameState.stats}
            };
            gameState.reformsThisPeriod = 0;
        }
        
        // 显示周期总结
        function showPeriodSummary() {
            const summary = document.getElementById('summary-content');
            const summaryContainer = document.getElementById('stats-summary');
            
            let html = '<div class="summary-item">周期总结：</div>';
            
            // 比较变化
            const changes = {
                '通识教育': gameState.stats.general - gameState.periodStartState.stats.general,
                '经典阅读': gameState.stats.classics - gameState.periodStartState.stats.classics,
                '教师支持': gameState.stats.faculty - gameState.periodStartState.stats.faculty,
                '学生满意度': gameState.stats.student - gameState.periodStartState.stats.student,
                '学术声望': gameState.prestige - gameState.periodStartState.prestige,
                '改革支持': gameState.support - gameState.periodStartState.support,
                '可用资源': gameState.resources - gameState.periodStartState.resources
            };
            
            Object.entries(changes).forEach(([name, change]) => {
                if (change !== 0) {
                    const sign = change > 0 ? '+' : '';
                    const className = change > 0 ? 'positive' : 'negative';
                    html += `<div class="summary-item">${name}: <span class="change-value ${className}">${sign}${change}</span></div>`;
                }
            });
            
            summary.innerHTML = html;
            summaryContainer.style.display = 'block';
        }
        
        // 添加动态指示器
        function addIndicator(text, value, type) {
            const target = document.getElementById(type === 'resources' ? 'resources' : 
                                    type === 'prestige' ? 'prestige' : 
                                    type === 'support' ? 'support' : 
                                    `${type}-bar`);
            
            if (!target) return;
            
            const indicator = document.createElement('div');
            indicator.className = 'change-indicator';
            indicator.textContent = `${value > 0 ? '+' : ''}${value} ${text}`;
            indicator.style.color = value > 0 ? 'var(--color-success)' : 'var(--color-danger)';
            indicator.style.position = 'absolute';
            indicator.style.zIndex = '1000';
            
            const rect = target.getBoundingClientRect();
            indicator.style.left = `${rect.left + rect.width/2}px`;
            indicator.style.top = `${rect.top}px`;
            
            document.body.appendChild(indicator);
            
            setTimeout(() => {
                indicator.remove();
            }, 1000);
        }
        
        // 更新UI
        function updateUI() {
            document.getElementById('period').textContent = gameState.period;
            document.getElementById('prestige').textContent = gameState.prestige;
            document.getElementById('support').textContent = gameState.support;
            document.getElementById('resources').textContent = gameState.resources;
            document.getElementById('reforms-count').textContent = gameState.reformsThisPeriod;
            
            document.getElementById('general-bar').style.width = `${gameState.stats.general}%`;
            document.getElementById('classics-bar').style.width = `${gameState.stats.classics}%`;
            document.getElementById('faculty-bar').style.width = `${gameState.stats.faculty}%`;
            document.getElementById('student-bar').style.width = `${gameState.stats.student}%`;
            
            // 更新周期显示
            const startYear = 1927 + gameState.period * 2;
            document.querySelector('.period-counter').innerHTML = 
                `<span class="emoji">⏳</span>第 ${gameState.period} 周期 (${startYear}-${startYear + 2})`;
            
            // 检查危险状态
            checkDangerState();
            
            // 随机显示名言
            if (Math.random() > 0.7) {
                const randomQuote = gameState.quotes[Math.floor(Math.random() * gameState.quotes.length)];
                document.getElementById('quote').innerHTML = `"${randomQuote}" — 赫钦斯`;
            }
        }
        
        // 检查危险状态
        function checkDangerState() {
            const elements = {
                prestige: {el: document.getElementById('prestige'), value: gameState.prestige},
                support: {el: document.getElementById('support'), value: gameState.support},
                resources: {el: document.getElementById('resources'), value: gameState.resources}
            };
            
            Object.entries(elements).forEach(([key, {el, value}]) => {
                if (value <= 10) {
                    el.classList.add('danger');
                    el.classList.remove('success', 'warning');
                } else if (value >= 80) {
                    el.classList.add('success');
                    el.classList.remove('danger', 'warning');
                } else if (value <= 30) {
                    el.classList.add('warning');
                    el.classList.remove('danger', 'success');
                } else {
                    el.classList.remove('danger', 'success', 'warning');
                }
            });
            
            const bars = {
                'general-bar': gameState.stats.general,
                'classics-bar': gameState.stats.classics,
                'faculty-bar': gameState.stats.faculty,
                'student-bar': gameState.stats.student
            };
            
            Object.entries(bars).forEach(([id, value]) => {
                const bar = document.getElementById(id).firstChild;
                if (value <= 10) {
                    bar.classList.add('danger');
                    bar.classList.remove('success', 'warning');
                } else if (value >= 80) {
                    bar.classList.add('success');
                    bar.classList.remove('danger', 'warning');
                } else if (value <= 30) {
                    bar.classList.add('warning');
                    bar.classList.remove('danger', 'success');
                } else {
                    bar.classList.remove('danger', 'success', 'warning');
                }
            });
            
            // 检查是否触发即时结局
            checkInstantEndings();
        }
        
        // 检查即时结局
        function checkInstantEndings() {
            if (gameState.resources <= 0) {
                showEnding("💰 资源耗尽", 
                    "经济困难导致改革中止！\n\n你最后的演讲是：'至少我们证明了理想很贵...'\n\n校友们纷纷表示：'早告诉过你，哲学不能当饭吃！'",
                    "赫钦斯：'没有钱，连苏格拉底都请不起！'");
                return;
            }
            
            if (gameState.stats.student <= 0) {
                showEnding("👨‍🎓 学生革命", 
                    "学生抗议迫使你辞职！\n\n他们高喊：'我们要学赚钱，不要学思考！'\n\n你离开时心想：'至少他们学会了抗议——这也是一种教育！'",
                    "赫钦斯：'好吧，至少他们学会了抗议——这也是一种教育！'");
                return;
            }
            
            if (gameState.stats.faculty <= 0) {
                showEnding("👨‍🏫 教师叛乱", 
                    "全体教师投票罢免你！\n\n他们说：'我们要教书，不要被你改革！'\n\n你离开时带走了那本《如何假装懂教育》的手稿...",
                    "赫钦斯：'有时候，教授们比学生更需要教育...'");
                return;
            }
            
            if (gameState.support <= 0) {
                showEnding("🏛️ 失去支持", 
                    "董事会一致决定中止你的改革！\n\n他们说：'我们需要的是校长，不是革命家！'\n\n你心想：'至少我试过了，虽然失败了...'",
                    "赫钦斯：'看来董事会更需要读《理想国》...'");
                return;
            }
            
            if (gameState.prestige <= 0) {
                showEnding("📰 声望扫地", 
                    "学校声誉跌至谷底！\n\n报纸标题：'芝加哥大学变成哲学俱乐部？'\n\n你安慰自己：'真理往往在开始时被视为谬误...'",
                    "赫钦斯：'真理往往在开始时被视为谬误...'");
                return;
            }
        }
        
        // 执行改革
        function performReform(reformType) {
            savePeriodStart();
            
            if (gameState.resources <= 0 && reformType !== 'fundraise') {
                showEvent("资源不足", "大学资源已经耗尽！只能选择'筹集资金'或'结束本周期'了...");
                return;
            }
            
            let cost = 0;
            let message = "";
            let event = "";
            
            switch (reformType) {
                case 'core':
                    cost = 10;
                    if (gameState.resources >= cost) {
                        gameState.stats.general += 15;
                        gameState.stats.classics += 10;
                        gameState.stats.faculty -= 5;
                        gameState.resources -= cost;
                        gameState.reformsImplemented.push("核心课程");
                        gameState.reformsThisPeriod++;
                        message = "你建立了通识教育核心课程体系！";
                        
                        addIndicator("通识", 15, "general");
                        addIndicator("经典", 10, "classics");
                        addIndicator("教师支持", -5, "faculty");
                        addIndicator("资源", -cost, "resources");
                        
                        if (Math.random() < 0.3) {
                            event = "老教授们抗议：'我这30年的专业课教案全白写了！'教师支持-5";
                            gameState.stats.faculty -= 5;
                            addIndicator("教师支持", -5, "faculty");
                        }
                    } else {
                        showEvent("资源不足", "资源不足以建立核心课程！需要更多资金支持。");
                        return;
                    }
                    break;
                    
                case 'great-books':
                    cost = 15;
                    if (gameState.resources >= cost) {
                        gameState.stats.classics += 20;
                        gameState.prestige += 10;
                        gameState.stats.student -= 5;
                        gameState.resources -= cost;
                        gameState.reformsImplemented.push("名著计划");
                        gameState.reformsThisPeriod++;
                        message = "你启动了西方名著阅读计划！";
                        
                        addIndicator("经典", 20, "classics");
                        addIndicator("声望", 10, "prestige");
                        addIndicator("学生满意", -5, "student");
                        addIndicator("资源", -cost, "resources");
                        
                        if (Math.random() < 0.3) {
                            event = "学生抱怨：'《理想国》能帮我们找到理想工作吗？'学生满意度-5";
                            gameState.stats.student -= 5;
                            addIndicator("学生满意", -5, "student");
                        }
                    } else {
                        showEvent("资源不足", "资源不足以启动名著计划！需要更多资金支持。");
                        return;
                    }
                    break;
                    
                case 'faculty':
                    cost = 5;
                    if (gameState.resources >= cost) {
                        gameState.stats.faculty += 15;
                        gameState.support += 5;
                        gameState.resources -= cost;
                        gameState.reformsImplemented.push("教师支持");
                        gameState.reformsThisPeriod++;
                        message = "你成功争取了更多教师支持改革！";
                        
                        addIndicator("教师支持", 15, "faculty");
                        addIndicator("支持", 5, "support");
                        addIndicator("资源", -cost, "resources");
                        
                        if (Math.random() < 0.2) {
                            event = "有教授悄悄说：'其实我也烦那些职业课...'教师支持+5";
                            gameState.stats.faculty += 5;
                            addIndicator("教师支持", 5, "faculty");
                        }
                    } else {
                        showEvent("资源不足", "资源不足以争取教师支持！");
                        return;
                    }
                    break;
                    
                case 'student':
                    cost = 8;
                    if (gameState.resources >= cost) {
                        gameState.stats.student += 20;
                        gameState.support += 5;
                        gameState.resources -= cost;
                        gameState.reformsImplemented.push("学生体验");
                        gameState.reformsThisPeriod++;
                        message = "你改善了学生的学习体验！";
                        
                        addIndicator("学生满意", 20, "student");
                        addIndicator("支持", 5, "support");
                        addIndicator("资源", -cost, "resources");
                        
                        if (Math.random() < 0.2) {
                            event = "学生发现：'原来柏拉图比我们想的还有趣！'学生满意度+5";
                            gameState.stats.student += 5;
                            addIndicator("学生满意", 5, "student");
                        }
                    } else {
                        showEvent("资源不足", "资源不足以改善学生体验！");
                        return;
                    }
                    break;
                    
                case 'fundraise':
                    cost = 0;
                    gameState.resources += 15;
                    gameState.prestige = Math.max(0, gameState.prestige - 5);
                    gameState.reformsThisPeriod++;
                        message = "你筹集了更多资金，但暂时牺牲了一些学术追求。";
                        
                    addIndicator("资源", 15, "resources");
                    addIndicator("声望", -5, "prestige");
                    
                    if (Math.random() < 0.3) {
                        event = "校友吐槽：'我捐钱是让你们教学生赚钱，不是教他们思考！'资源+10";
                        gameState.resources += 10;
                        addIndicator("资源", 10, "resources");
                    }
                    break;
            }
            
            let fullMessage = message;
            if (event) {
                fullMessage += `\n\n🤣 ${event}`;
            }
            
            if (Math.random() > 0.7) {
                const randomQuote = gameState.quotes[Math.floor(Math.random() * gameState.quotes.length)];
                fullMessage += `\n\n💬 赫钦斯："${randomQuote}"`;
            }
            
            showEvent("改革实施", fullMessage);
            updateUI();
        }
        
        // 结束周期
        function endPeriod() {
            // 显示周期总结
            showPeriodSummary();
            
            // 随机事件
            let eventMessage = "";
            if (Math.random() > 0.3) {
                const randomEvent = gameState.randomEvents[Math.floor(Math.random() * gameState.randomEvents.length)];
                eventMessage = randomEvent.description;
                randomEvent.effect();
            }
            
            // 进入下一周期
            setTimeout(() => {
                gameState.period++;
                gameState.year += 2;
                
                // 每周期基础资源增加
                gameState.resources += 10;
                addIndicator("资源", 10, "resources");
                
                // 保存新周期开始状态
                savePeriodStart();
                
                // 检查是否达到最终周期
                if (gameState.period > 8) {
                    checkEndings();
                    return;
                }
                
                // 隐藏周期总结
                document.getElementById('stats-summary').style.display = 'none';
                
                updateUI();
                
                if (eventMessage) {
                    showEvent("周期事件", eventMessage);
                } else {
                    showEvent("新周期开始", "新的两年周期开始了！继续推进你的改革计划吧！");
                }
            }, 2000);
        }
        
        // 检查结局
        function checkEndings() {
            for (const ending of gameState.endings) {
                if (ending.condition()) {
                    showEnding(ending.title, ending.description, ending.quote);
                    return;
                }
            }
            
            // 默认结局
            showEnding("🤷 普通结局", 
                "你的改革既不算成功也不算失败。\n\n芝加哥大学继续在传统与创新之间摇摆...\n\n至少你没有被赶出校园，这已经是个小胜利了！", 
                "赫钦斯：'有时候，不失败就是最大的成功！'");
        }
        
        // 显示结局
        function showEnding(title, description, quote) {
            document.getElementById('ending-title').textContent = title;
            document.getElementById('ending-description').innerHTML = description.replace(/\n/g, '<br>');
            document.getElementById('ending-quote').textContent = quote;
            document.getElementById('ending-modal').style.display = 'flex';
        }
        
        // 显示事件弹窗
        function showEvent(title, description) {
            document.getElementById('event-title').textContent = title;
            document.getElementById('event-description').innerHTML = description.replace(/\n/g, '<br>');
            document.getElementById('event-modal').style.display = 'flex';
        }
        
        // 关闭弹窗
        function closeModal() {
            document.getElementById('event-modal').style.display = 'none';
            document.getElementById('ending-modal').style.display = 'none';
            
            // 如果是事件模态框关闭后，自动继续游戏
            if (gameState.period <= 8) {
                updateUI();
            }
        }
        
        // 初始化游戏
        savePeriodStart();
        updateUI();
    </script>
</body>
</html>
