<!DOCTYPE html>
<html lang="zh-CN">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>GAIR 2025 电子会刊</title>
    <style>
        * { margin: 0; padding: 0; box-sizing: border-box; }
        body {
            font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Helvetica, Arial, sans-serif;
            line-height: 1.6;
            color: #333;
            max-width: 800px;
            margin: 0 auto;
            padding: 20px;
            background: linear-gradient(135deg, #f5f7fa 0%, #c3cfe2 100%);
            min-height: 100vh;
        }
        .header {
            text-align: center;
            margin-bottom: 30px;
            padding: 20px;
            background: white;
            border-radius: 15px;
            box-shadow: 0 4px 20px rgba(0,0,0,0.1);
        }
        .logo {
            font-size: 2.5em;
            font-weight: 900;
            background: linear-gradient(90deg, #4A00E0, #8E2DE2);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
            margin-bottom: 10px;
        }
        .subtitle {
            color: #666;
            font-size: 1.2em;
            margin-bottom: 15px;
        }
        .content {
            background: white;
            padding: 30px;
            border-radius: 15px;
            box-shadow: 0 4px 20px rgba(0,0,0,0.1);
            margin-bottom: 30px;
        }
        .pdf-section {
            text-align: center;
            padding: 30px;
            border: 2px dashed #4A00E0;
            border-radius: 10px;
            margin: 30px 0;
            background: #f8f9ff;
        }
        .btn {
            display: inline-block;
            padding: 15px 40px;
            background: linear-gradient(90deg, #4A00E0, #8E2DE2);
            color: white;
            text-decoration: none;
            border-radius: 50px;
            font-size: 1.2em;
            font-weight: bold;
            margin: 15px;
            transition: transform 0.3s, box-shadow 0.3s;
            box-shadow: 0 4px 15px rgba(74, 0, 224, 0.3);
        }
        .btn:hover {
            transform: translateY(-2px);
            box-shadow: 0 6px 20px rgba(74, 0, 224, 0.4);
        }
        .qrcode-section {
            text-align: center;
            margin-top: 30px;
            padding: 20px;
        }
        .instructions {
            margin-top: 30px;
            padding: 20px;
            background: #f0f4ff;
            border-radius: 10px;
            font-size: 0.95em;
        }
        .instructions ul {
            list-style: none;
            padding-left: 20px;
        }
        .instructions li {
            margin: 8px 0;
            position: relative;
            padding-left: 25px;
        }
        .instructions li:before {
            content: "✓";
            position: absolute;
            left: 0;
            color: #4A00E0;
            font-weight: bold;
        }
        .footer {
            text-align: center;
            margin-top: 30px;
            color: #666;
            font-size: 0.9em;
            padding: 20px;
        }
        @media (max-width: 768px) {
            body { padding: 10px; }
            .content { padding: 20px; }
            .btn { padding: 12px 30px; font-size: 1em; }
        }
    </style>
</head>
<body>
    <div class="header">
        <div class="logo">GAIR 2025</div>
        <div class="subtitle">全球人工智能与机器人大会</div>
        <h1>电子会刊 Digital Brochure</h1>
    </div>

    <div class="content">
        <div class="pdf-section">
            <h2>📚 会刊下载</h2>
            <p>点击下方按钮下载或查看完整电子会刊</p>
            <a href="GAIR2025 电子会刊.pdf" class="btn" download="GAIR2025_电子会刊.pdf">
                ⬇️ 下载会刊 (PDF)
            </a>
            <a href="GAIR2025 电子会刊.pdf" class="btn" target="_blank">
                👁️ 在线查看
            </a>
        </div>

        <div class="qrcode-section">
            <h3>📱 手机扫码访问</h3>
            <p>使用手机扫描二维码，直接查看会刊</p>
            <!-- 这里稍后放置生成的二维码 -->
            <div style="margin: 20px auto; width: 200px; height: 200px; background: #f0f0f0; border-radius: 10px; display: flex; align-items: center; justify-content: center; color: #999;">
                二维码将在此显示
            </div>
        </div>

        <div class="instructions">
            <h3>使用说明</h3>
            <ul>
                <li>推荐使用最新版浏览器查看</li>
                <li>PDF文件大小：约 [文件大小] MB</li>
                <li>支持手机、平板、电脑全设备访问</li>
                <li>如需打印，请下载后使用专业PDF阅读器</li>
                <li>本链接永久有效，可随时访问</li>
            </ul>
        </div>
    </div>

    <div class="footer">
        <p>© 2025 GAIR 全球人工智能与机器人大会 | 主办方：GAIR研究院 & 雷峰网</p>
        <p>本页面托管于 GitHub Pages，提供永久访问服务</p>
    </div>

    <script>
        // 自动获取并显示文件大小
        fetch('GAIR2025 电子会刊.pdf')
            .then(response => {
                const size = response.headers.get('content-length');
                if (size) {
                    const mb = (size / (1024*1024)).toFixed(1);
                    document.querySelector('.instructions li:nth-child(2)').innerHTML = 
                        `PDF文件大小：约 ${mb} MB`;
                }
            })
            .catch(() => {
                // 如果无法获取大小，显示默认文本
                document.querySelector('.instructions li:nth-child(2)').innerHTML = 
                    'PDF文件大小：自动获取中...';
            });
    </script>
</body>
</html>
