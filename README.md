# test[index.html](https://github.com/user-attachments/files/22990213/index.html)
<!DOCTYPE html>
<html lang="zh-CN">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>社会工作案例训练器</title>
    <style>
        body {
            font-family: Arial, sans-serif;
            max-width: 800px;
            margin: 0 auto;
            padding: 20px;
            text-align: center;
        }
        .case-card {
            border: 2px solid #3498db;
            border-radius: 10px;
            padding: 20px;
            margin: 20px 0;
            background-color: #f8f9fa;
        }
        button {
            background-color: #3498db;
            color: white;
            border: none;
            padding: 10px 20px;
            border-radius: 5px;
            cursor: pointer;
            font-size: 16px;
        }
        button:hover {
            background-color: #2980b9;
        }
        .filter-options {
            margin: 20px 0;
        }
    </style>
</head>
<body>
    <h1>社会工作案例训练器</h1>
    
    <div class="filter-options">
        <label>筛选类型：</label>
        <select id="caseFilter">
            <option value="all">全部</option>
            <option value="difficulty-easy">初级（简单情绪）</option>
            <option value="difficulty-hard">高级（隐藏情绪）</option>
            <option value="type-life">生活困扰</option>
            <option value="type-emotion">真实情绪</option>
            <option value="type-paradox">反向倾听</option>
        </select>
    </div>

    <button onclick="randomCase()">随机抽取案例</button>
    
    <div id="caseDisplay" class="case-card">
        <p>点击上方按钮随机抽取案例...</p>
    </div>

    <script>
        // 案例数据库（可扩展）
        const cases = [
            { text: "室友总是不打招呼就用我的东西，我委婉提过，她却说我小题大做。", type: "type-life", difficulty: "difficulty-easy" },
            { text: "‘我刚被裁员，但无所谓，正好休息。’（说话时握紧拳头）", type: "type-paradox", difficulty: "difficulty-hard" },
            { text: "奶奶去世后，我看到她的照片就会哭，但她答应过要参加我的毕业典礼的...", type: "type-emotion", difficulty: "difficulty-easy" },
            { text: "‘我男友劈腿了，反正男人多的是。’（语气颤抖）", type: "type-paradox", difficulty: "difficulty-hard" },
            { text: "我爸妈天天吵架，我妈总打电话给我哭诉，但我帮不上忙。", type: "type-life", difficulty: "difficulty-easy" },
            /* 生活困扰类 */
    { text: "小组作业里有个同学从不做事，却要挂名，我该直接告诉老师吗？", type: "type-life", difficulty: "difficulty-easy" },
    { text: "我想转专业，但父母坚持让我学会计，说‘稳当’", type: "type-life", difficulty: "difficulty-easy" },
    { text: "疫情后回到线下课，我突然害怕和人对视，手心总是出汗", type: "type-life", difficulty: "difficulty-hard" },
    /* 真实情绪类 */
    { text: "看到前任在朋友圈晒新恋情，我立刻屏蔽了他，但整晚睡不着", type: "type-emotion", difficulty: "difficulty-easy" },
    { text: "我妈说‘你只管读书，别的不用管’，可我已经25岁了", type: "type-emotion", difficulty: "difficulty-hard" },
    { text: "我被性骚扰了，但对方是行业大佬，举报可能毁了我的实习机会", type: "type-emotion", difficulty: "difficulty-hard" },
    /* 反向倾听类 */
    { text: "‘我抑郁症早好了，只是偶尔不想起床而已’（避开眼神）", type: "type-paradox", difficulty: "difficulty-hard" },
    { text: "‘我家暴我爸？他活该！’（突然提高音量）", type: "type-paradox", difficulty: "difficulty-hard" },
    { text: "‘公司裁员名单没我，可惜啊，不然能拿赔偿金’（反复刷新邮箱）", type: "type-paradox", difficulty: "difficulty-hard" }
];
            { text: "‘明天演讲我一点也不紧张。’（频繁搓手）", type: "type-paradox", difficulty: "difficulty-hard" },
            // 可继续添加更多案例...
        ];

        function randomCase() {
            const filter = document.getElementById("caseFilter").value;
            let filteredCases = cases;

            // 筛选逻辑
            if (filter !== "all") {
                filteredCases = cases.filter(c => c.type === filter || c.difficulty === filter);
            }

            if (filteredCases.length === 0) {
                document.getElementById("caseDisplay").innerHTML = "<p>没有匹配的案例，请调整筛选条件。</p>";
                return;
            }

            const randomIndex = Math.floor(Math.random() * filteredCases.length);
            const selectedCase = filteredCases[randomIndex];
            
            document.getElementById("caseDisplay").innerHTML = `
                <h3>案例情境</h3>
                <p>${selectedCase.text}</p>
                <p><small>类型：${selectedCase.type.replace("type-", "").replace("difficulty-", "")} | 难度：${selectedCase.difficulty.replace("difficulty-", "")}</small></p>
            `;
        }
    </script>
</body>
</html>
