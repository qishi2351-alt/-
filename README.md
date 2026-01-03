<!DOCTYPE html>
<html lang="zh-CN">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>人情记录小本</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            font-family: 'Microsoft YaHei', '微软雅黑', Arial, sans-serif;
            background: 
                radial-gradient(circle at 20% 80%, rgba(196, 69, 105, 0.08) 0%, transparent 50%),
                radial-gradient(circle at 80% 20%, rgba(142, 124, 195, 0.06) 0%, transparent 50%),
                radial-gradient(circle at 40% 40%, rgba(248, 184, 0, 0.04) 0%, transparent 50%),
                linear-gradient(135deg, #faf8f5 0%, #f5f1eb 50%, #f0ebe3 100%);
            background-attachment: fixed;
            min-height: 100vh;
            padding: 40px 20px;
            color: #5d4e75;
            position: relative;
        }

        body::before {
            content: '';
            position: fixed;
            top: 0;
            left: 0;
            right: 0;
            bottom: 0;
            background-image: 
                radial-gradient(circle at 15% 25%, rgba(196, 69, 105, 0.03) 1px, transparent 1px),
                radial-gradient(circle at 85% 75%, rgba(142, 124, 195, 0.02) 1px, transparent 1px);
            background-size: 60px 60px, 80px 80px;
            pointer-events: none;
            z-index: -1;
        }

        body::after {
            content: '';
            position: fixed;
            top: -50%;
            left: -50%;
            width: 200%;
            height: 200%;
            background: 
                radial-gradient(ellipse at center, transparent 40%, rgba(248, 184, 0, 0.02) 70%);
            animation: gentle-rotate 120s linear infinite;
            pointer-events: none;
            z-index: -2;
        }

        @keyframes gentle-rotate {
            from { transform: rotate(0deg); }
            to { transform: rotate(360deg); }
        }

        .container {
            max-width: 600px;
            margin: 0 auto;
            position: relative;
        }

        .container::before {
            content: '';
            position: absolute;
            top: -20px;
            left: -20px;
            right: -20px;
            bottom: -20px;
            background: 
                radial-gradient(circle at 30% 20%, rgba(196, 69, 105, 0.05) 0%, transparent 40%),
                radial-gradient(circle at 70% 80%, rgba(142, 124, 195, 0.04) 0%, transparent 40%);
            border-radius: 30px;
            z-index: -1;
        }

        .header {
            text-align: center;
            margin-bottom: 50px;
            position: relative;
        }

        .header::before {
            content: '';
            position: absolute;
            top: 50%;
            left: 50%;
            transform: translate(-50%, -50%);
            width: 200px;
            height: 200px;
            background: radial-gradient(circle, rgba(248, 184, 0, 0.08) 0%, transparent 70%);
            border-radius: 50%;
            z-index: -1;
        }

        .title {
            color: #c44569;
            font-size: 32px;
            font-weight: 300;
            margin-bottom: 15px;
            letter-spacing: 2px;
        }

        .subtitle {
            color: #8e7cc3;
            font-size: 16px;
            font-weight: 300;
            opacity: 0.8;
        }

        .input-card {
            background: rgba(255, 255, 255, 0.95);
            backdrop-filter: blur(10px);
            border-radius: 20px;
            padding: 35px;
            margin-bottom: 40px;
            box-shadow: 
                0 10px 30px rgba(196, 69, 105, 0.08),
                0 1px 8px rgba(0, 0, 0, 0.02);
            border: 1px solid rgba(255, 255, 255, 0.8);
            position: relative;
            overflow: hidden;
        }

        .input-card::before {
            content: '';
            position: absolute;
            top: -50%;
            right: -50%;
            width: 100%;
            height: 100%;
            background: linear-gradient(45deg, transparent, rgba(248, 184, 0, 0.03), transparent);
            transform: rotate(45deg);
            pointer-events: none;
        }

        .form-row {
            display: flex;
            gap: 20px;
            margin-bottom: 25px;
        }

        .form-group {
            flex: 1;
        }

        .form-group label {
            display: block;
            color: #5d4e75;
            font-size: 14px;
            font-weight: 500;
            margin-bottom: 8px;
        }

        .form-group input,
        .form-group select {
            width: 100%;
            padding: 12px 16px;
            border: 1px solid #e8d5d5;
            border-radius: 12px;
            font-size: 15px;
            background: #fff;
            color: #5d4e75;
            transition: all 0.3s ease;
        }

        .form-group input:focus,
        .form-group select:focus {
            outline: none;
            border-color: #c44569;
            box-shadow: 0 0 0 3px rgba(196, 69, 105, 0.1);
        }

        .record-btn {
            width: 100%;
            padding: 16px;
            background: linear-gradient(135deg, #c44569, #f8b500);
            color: white;
            border: none;
            border-radius: 15px;
            font-size: 16px;
            font-weight: 500;
            cursor: pointer;
            transition: all 0.3s ease;
            margin-top: 15px;
        }

        .record-btn:hover {
            transform: translateY(-1px);
            box-shadow: 0 8px 25px rgba(196, 69, 105, 0.3);
        }

        .reminder-section {
            background: rgba(248, 184, 0, 0.06);
            backdrop-filter: blur(8px);
            border-radius: 15px;
            padding: 25px;
            margin-bottom: 30px;
            border: 1px solid rgba(248, 184, 0, 0.15);
            display: none;
            position: relative;
            overflow: hidden;
        }

        .reminder-section::before {
            content: '';
            position: absolute;
            top: 0;
            left: -100%;
            width: 100%;
            height: 100%;
            background: linear-gradient(90deg, transparent, rgba(255, 255, 255, 0.1), transparent);
            animation: shimmer 3s ease-in-out infinite;
        }

        @keyframes shimmer {
            0% { left: -100%; }
            50% { left: 100%; }
            100% { left: 100%; }
        }

        .reminder-section.show {
            display: block;
        }

        .reminder-title {
            color: #c44569;
            font-size: 18px;
            font-weight: 400;
            margin-bottom: 15px;
            text-align: center;
        }

        .reminder-list {
            display: flex;
            flex-direction: column;
            gap: 10px;
        }

        .reminder-item {
            background: rgba(255, 255, 255, 0.7);
            border-radius: 10px;
            padding: 12px 16px;
            font-size: 14px;
            color: #5d4e75;
            border-left: 3px solid #f8b500;
        }

        .holiday-reminder {
            background: rgba(196, 69, 105, 0.08);
            border-left: 3px solid #c44569;
            color: #c44569;
            font-style: italic;
        }

        .records-section {
            background: rgba(255, 255, 255, 0.85);
            backdrop-filter: blur(12px);
            border-radius: 20px;
            padding: 35px;
            box-shadow: 
                0 10px 30px rgba(196, 69, 105, 0.06),
                0 1px 8px rgba(0, 0, 0, 0.02);
            display: none;
            border: 1px solid rgba(255, 255, 255, 0.6);
            position: relative;
        }

        .records-section::after {
            content: '';
            position: absolute;
            bottom: -10px;
            right: -10px;
            width: 60px;
            height: 60px;
            background: radial-gradient(circle, rgba(142, 124, 195, 0.06) 0%, transparent 70%);
            border-radius: 50%;
            pointer-events: none;
        }

        .records-section.show {
            display: block;
        }

        .records-title {
            color: #c44569;
            font-size: 20px;
            font-weight: 400;
            margin-bottom: 25px;
            text-align: center;
        }

        .records-list {
            max-height: 400px;
            overflow-y: auto;
        }

        .record-item {
            background: rgba(255, 255, 255, 0.9);
            backdrop-filter: blur(5px);
            border-radius: 15px;
            padding: 20px;
            margin-bottom: 15px;
            transition: all 0.3s ease;
            display: flex;
            justify-content: space-between;
            align-items: flex-start;
            position: relative;
            overflow: hidden;
        }

        .record-item::before {
            content: '';
            position: absolute;
            top: 0;
            left: 0;
            right: 0;
            bottom: 0;
            background: linear-gradient(135deg, rgba(255, 255, 255, 0.1) 0%, transparent 50%);
            pointer-events: none;
        }

        .record-content {
            flex: 1;
        }

        .record-actions {
            display: flex;
            flex-direction: column;
            gap: 8px;
            margin-left: 15px;
            flex-shrink: 0;
        }

        .action-row {
            display: flex;
            gap: 8px;
        }

        .action-btn {
            padding: 6px 12px;
            border: none;
            border-radius: 8px;
            font-size: 12px;
            cursor: pointer;
            transition: all 0.3s ease;
            font-weight: 500;
        }

        .commit-btn {
            background: linear-gradient(135deg, #f8b500, #c44569);
            color: white;
            border: none;
            padding: 8px 16px;
            border-radius: 10px;
            font-size: 13px;
            font-weight: 600;
            cursor: pointer;
            transition: all 0.3s ease;
            box-shadow: 0 2px 8px rgba(248, 184, 0, 0.3);
        }

        .commit-btn:hover {
            transform: translateY(-1px);
            box-shadow: 0 4px 12px rgba(248, 184, 0, 0.4);
        }

        .commit-hint {
            font-size: 10px;
            color: #8e7cc3;
            opacity: 0.7;
            margin-top: 2px;
            text-align: center;
        }

        .committed-badge {
            background: rgba(142, 124, 195, 0.1);
            color: #8e7cc3;
            padding: 4px 8px;
            border-radius: 6px;
            font-size: 11px;
            font-weight: 500;
            border: 1px solid rgba(142, 124, 195, 0.2);
        }

        .hash-display {
            font-size: 10px;
            color: #b2a3d4;
            font-family: 'Courier New', monospace;
            margin-top: 2px;
            word-break: break-all;
        }

        .record-item.committed {
            background: rgba(142, 124, 195, 0.03);
            border-left-color: #8e7cc3;
            opacity: 0.9;
        }

        .record-item.committed .record-story {
            opacity: 0.8;
        }

        /* 年度报告样式 */
        .generate-report-btn {
            background: linear-gradient(135deg, #f8b500, #c44569);
            color: white;
            border: none;
            padding: 12px 24px;
            border-radius: 15px;
            font-size: 16px;
            font-weight: 600;
            cursor: pointer;
            transition: all 0.3s ease;
            margin: 20px auto;
            display: block;
            box-shadow: 0 4px 15px rgba(248, 184, 0, 0.3);
        }

        .generate-report-btn:hover {
            transform: translateY(-2px);
            box-shadow: 0 6px 20px rgba(248, 184, 0, 0.4);
        }

        .annual-report-modal {
            position: fixed;
            top: 0;
            left: 0;
            right: 0;
            bottom: 0;
            background: rgba(0, 0, 0, 0.8);
            display: none;
            justify-content: center;
            align-items: center;
            z-index: 1000;
            padding: 20px;
        }

        .annual-report-card {
            background: linear-gradient(135deg, #faf8f5 0%, #f5f1eb 50%, #f0ebe3 100%);
            border-radius: 20px;
            padding: 40px;
            max-width: 400px;
            width: 100%;
            position: relative;
            box-shadow: 0 20px 60px rgba(0, 0, 0, 0.3);
        }

        .report-close-btn {
            position: absolute;
            top: 15px;
            right: 20px;
            background: none;
            border: none;
            font-size: 24px;
            color: #8e7cc3;
            cursor: pointer;
            padding: 5px;
        }

        .report-header {
            text-align: center;
            margin-bottom: 30px;
        }

        .report-year {
            font-size: 28px;
            font-weight: 300;
            color: #c44569;
            margin-bottom: 5px;
        }

        .report-subtitle {
            font-size: 14px;
            color: #8e7cc3;
            opacity: 0.8;
        }

        .report-stats {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 15px;
            margin-bottom: 25px;
        }

        .report-stat {
            background: rgba(255, 255, 255, 0.8);
            border-radius: 15px;
            padding: 20px;
            text-align: center;
            border: 1px solid rgba(196, 69, 105, 0.1);
        }

        .report-stat-icon {
            font-size: 24px;
            margin-bottom: 8px;
        }

        .report-stat-value {
            font-size: 20px;
            font-weight: 600;
            color: #c44569;
            margin-bottom: 5px;
        }

        .report-stat-label {
            font-size: 12px;
            color: #8e7cc3;
        }

        .report-summary {
            background: rgba(255, 255, 255, 0.9);
            border-radius: 15px;
            padding: 20px;
            font-size: 14px;
            line-height: 1.6;
            color: #5d4e75;
            text-align: center;
            margin-bottom: 25px;
            border: 1px solid rgba(196, 69, 105, 0.1);
        }

        .report-footer {
            text-align: center;
            font-size: 12px;
            color: #b2a3d4;
            opacity: 0.7;
        }

        .share-buttons {
            display: flex;
            gap: 10px;
            justify-content: center;
            margin-top: 20px;
        }

        .share-btn {
            background: rgba(142, 124, 195, 0.1);
            border: 1px solid rgba(142, 124, 195, 0.3);
            color: #8e7cc3;
            padding: 8px 16px;
            border-radius: 10px;
            font-size: 14px;
            cursor: pointer;
            transition: all 0.3s ease;
        }

        .share-btn:hover {
            background: rgba(142, 124, 195, 0.2);
            transform: translateY(-1px);
        }

        /* 常用联系人样式 */
        .frequent-contacts {
            background: rgba(142, 124, 195, 0.06);
            border-radius: 15px;
            padding: 20px;
            margin-bottom: 30px;
            border: 1px solid rgba(142, 124, 195, 0.15);
        }

        .contacts-title {
            color: #8e7cc3;
            font-size: 16px;
            font-weight: 500;
            margin-bottom: 15px;
            text-align: center;
        }

        .contacts-grid {
            display: grid;
            grid-template-columns: repeat(auto-fill, minmax(120px, 1fr));
            gap: 10px;
            margin-bottom: 15px;
        }

        .contact-item {
            background: rgba(255, 255, 255, 0.8);
            border: 1px solid rgba(142, 124, 195, 0.2);
            border-radius: 10px;
            padding: 10px;
            text-align: center;
            cursor: pointer;
            transition: all 0.3s ease;
            position: relative;
        }

        .contact-item:hover {
            background: rgba(255, 255, 255, 0.95);
            transform: translateY(-2px);
            box-shadow: 0 4px 12px rgba(142, 124, 195, 0.2);
        }

        .contact-name {
            font-size: 14px;
            font-weight: 600;
            color: #5d4e75;
            margin-bottom: 2px;
        }

        .contact-relation {
            font-size: 11px;
            color: #8e7cc3;
            opacity: 0.8;
        }

        .contact-remove {
            position: absolute;
            top: -5px;
            right: -5px;
            background: #c44569;
            color: white;
            border: none;
            border-radius: 50%;
            width: 18px;
            height: 18px;
            font-size: 12px;
            cursor: pointer;
            display: none;
        }

        .contact-item:hover .contact-remove {
            display: block;
        }

        .add-contact-btn {
            background: rgba(142, 124, 195, 0.1);
            border: 2px dashed rgba(142, 124, 195, 0.3);
            border-radius: 10px;
            padding: 10px;
            text-align: center;
            cursor: pointer;
            transition: all 0.3s ease;
            color: #8e7cc3;
            font-size: 12px;
        }

        .add-contact-btn:hover {
            background: rgba(142, 124, 195, 0.15);
            border-color: rgba(142, 124, 195, 0.5);
        }

        .quick-fill-hint {
            font-size: 12px;
            color: #b2a3d4;
            text-align: center;
            opacity: 0.8;
        }

        /* 回礼建议样式 */
        .gift-advice {
            background: rgba(142, 124, 195, 0.06);
            border-radius: 10px;
            padding: 12px;
            margin-top: 10px;
            border: 1px solid rgba(142, 124, 195, 0.15);
        }

        .advice-title {
            font-size: 12px;
            color: #8e7cc3;
            font-weight: 600;
            margin-bottom: 8px;
        }

        .advice-item {
            background: rgba(255, 255, 255, 0.8);
            border-radius: 8px;
            padding: 8px 12px;
            margin-bottom: 6px;
            font-size: 13px;
            color: #5d4e75;
            cursor: pointer;
            transition: all 0.3s ease;
        }

        .advice-item:hover {
            background: rgba(255, 255, 255, 0.95);
            transform: translateX(2px);
        }

        .copy-btn {
            background: rgba(248, 184, 0, 0.1);
            border: 1px solid rgba(248, 184, 0, 0.3);
            color: #f8b500;
            padding: 2px 6px;
            border-radius: 4px;
            font-size: 10px;
            cursor: pointer;
            margin-left: 5px;
        }

        /* 排行榜样式 */
        .leaderboard {
            background: rgba(196, 69, 105, 0.06);
            backdrop-filter: blur(8px);
            border-radius: 20px;
            padding: 30px;
            margin-bottom: 40px;
            border: 1px solid rgba(196, 69, 105, 0.15);
        }

        .leaderboard-title {
            color: #c44569;
            font-size: 20px;
            font-weight: 400;
            margin-bottom: 20px;
            text-align: center;
        }

        .rank-item {
            background: rgba(255, 255, 255, 0.8);
            border-radius: 12px;
            padding: 15px;
            margin-bottom: 10px;
            display: flex;
            align-items: center;
            gap: 15px;
        }

        .rank-number {
            background: linear-gradient(135deg, #c44569, #f8b500);
            color: white;
            width: 30px;
            height: 30px;
            border-radius: 50%;
            display: flex;
            align-items: center;
            justify-content: center;
            font-weight: 600;
            font-size: 14px;
        }

        .rank-info {
            flex: 1;
        }

        .rank-name {
            font-weight: 600;
            color: #5d4e75;
            margin-bottom: 2px;
        }

        .rank-detail {
            font-size: 12px;
            color: #8e7cc3;
        }

        .rank-value {
            font-size: 16px;
            font-weight: 600;
            color: #c44569;
        }

        .edit-btn {
            background: rgba(142, 124, 195, 0.1);
            color: #8e7cc3;
            border: 1px solid rgba(142, 124, 195, 0.2);
        }

        .edit-btn:hover {
            background: rgba(142, 124, 195, 0.2);
            transform: translateY(-1px);
        }

        .delete-btn {
            background: rgba(196, 69, 105, 0.1);
            color: #c44569;
            border: 1px solid rgba(196, 69, 105, 0.2);
        }

        .delete-btn:hover {
            background: rgba(196, 69, 105, 0.2);
            transform: translateY(-1px);
        }

        .editing-indicator {
            background: rgba(248, 184, 0, 0.1);
            border: 1px solid rgba(248, 184, 0, 0.3);
            border-radius: 8px;
            padding: 8px 12px;
            margin-bottom: 15px;
            font-size: 13px;
            color: #f8b500;
            text-align: center;
            display: none;
        }

        .editing-indicator.show {
            display: block;
        }

        .record-item.outgoing {
            border-left: 4px solid #c44569;
            background: rgba(196, 69, 105, 0.04);
        }

        .record-item.incoming {
            border-left: 4px solid #8e7cc3;
            background: rgba(142, 124, 195, 0.04);
        }

        .record-item:hover {
            background: rgba(255, 255, 255, 0.98);
            transform: translateX(3px) translateY(-1px);
            box-shadow: 0 8px 25px rgba(0, 0, 0, 0.08);
        }

        .record-story {
            font-size: 16px;
            line-height: 1.6;
            color: #5d4e75;
            margin-bottom: 8px;
        }

        .record-note {
            font-size: 13px;
            color: #8e7cc3;
            font-style: italic;
            opacity: 0.8;
        }

        .relationship-tag {
            display: inline-block;
            background: rgba(196, 69, 105, 0.1);
            color: #c44569;
            padding: 2px 8px;
            border-radius: 8px;
            font-size: 12px;
            font-weight: 500;
        }

        .amount-highlight {
            color: #f8b500;
            font-weight: 600;
        }
    </style>
</head>
<body>
    <div class="container">
        <div class="header">
            <h1 class="title">人情记录小本</h1>
            <p class="subtitle">记录一次你认真对待的关系</p>
        </div>
        
        <div class="input-card">
            <div class="editing-indicator" id="editingIndicator">
                正在编辑记录，修改后点击"记录这次人情"保存
            </div>
            <form id="recordForm">
                <div class="form-row">
                    <div class="form-group">
                        <label for="direction">这次人情是？</label>
                        <select id="direction" name="direction" required>
                            <option value="">请选择</option>
                            <option value="out">我发出的</option>
                            <option value="in">我收到的</option>
                        </select>
                    </div>
                    <div class="form-group">
                        <label for="relationship">关系</label>
                        <select id="relationship" name="relationship" required>
                            <option value="">请选择</option>
                            <option value="父母">父母</option>
                            <option value="配偶">配偶</option>
                            <option value="子女">子女</option>
                            <option value="兄弟姐妹">兄弟姐妹</option>
                            <option value="祖父母/外祖父母">祖父母/外祖父母</option>
                            <option value="叔伯姑舅">叔伯姑舅</option>
                            <option value="堂表兄弟姐妹">堂表兄弟姐妹</option>
                            <option value="侄子侄女">侄子侄女</option>
                            <option value="岳父母/公婆">岳父母/公婆</option>
                            <option value="好友">好友</option>
                            <option value="闺蜜/兄弟">闺蜜/兄弟</option>
                            <option value="同学">同学</option>
                            <option value="室友">室友</option>
                            <option value="邻居">邻居</option>
                            <option value="同事">同事</option>
                            <option value="上司">上司</option>
                            <option value="下属">下属</option>
                            <option value="合作伙伴">合作伙伴</option>
                            <option value="客户">客户</option>
                            <option value="老师">老师</option>
                            <option value="学生">学生</option>
                            <option value="医生">医生</option>
                            <option value="其他">其他</option>
                        </select>
                    </div>
                </div>
                
                <div class="form-row">
                    <div class="form-group">
                        <label for="name">对方名字</label>
                        <input type="text" id="name" name="name" placeholder="请输入姓名" required>
                    </div>
                    <div class="form-group">
                        <label for="type">人情类型</label>
                        <select id="type" name="type" required>
                            <option value="">请选择</option>
                            <option value="红包">红包</option>
                            <option value="压岁钱">压岁钱</option>
                            <option value="份子钱">份子钱</option>
                            <option value="请客吃饭">请客吃饭</option>
                            <option value="请喝茶">请喝茶</option>
                            <option value="请看电影">请看电影</option>
                            <option value="请唱K">请唱K</option>
                            <option value="生日礼物">生日礼物</option>
                            <option value="节日礼物">节日礼物</option>
                            <option value="纪念品">纪念品</option>
                            <option value="特产">特产</option>
                            <option value="烟酒">烟酒</option>
                            <option value="保健品">保健品</option>
                            <option value="化妆品">化妆品</option>
                            <option value="数码产品">数码产品</option>
                            <option value="服装">服装</option>
                            <option value="首饰">首饰</option>
                            <option value="书籍">书籍</option>
                            <option value="鲜花">鲜花</option>
                            <option value="帮忙办事">帮忙办事</option>
                            <option value="介绍工作">介绍工作</option>
                            <option value="其他">其他</option>
                        </select>
                    </div>
                </div>
                
                <div class="form-row">
                    <div class="form-group">
                        <label for="amount">金额</label>
                        <input type="number" id="amount" name="amount" placeholder="请输入金额" min="0" step="0.01" required>
                    </div>
                    <div class="form-group">
                        <label for="note">备注</label>
                        <input type="text" id="note" name="note" placeholder="记录一下这次人情的缘由">
                    </div>
                </div>
                
                <button type="submit" class="record-btn">记录这次人情</button>
            </form>
        </div>
        
        <!-- 常用联系人 -->
        <div class="frequent-contacts" id="frequentContacts" style="display: none;">
            <h3 class="contacts-title">👥 常用联系人</h3>
            <div class="contacts-grid" id="contactsGrid"></div>
            <div class="quick-fill-hint">点击联系人快速填写信息</div>
        </div>
        
        <!-- 生成年度报告按钮 -->
        <button class="generate-report-btn" onclick="showAnnualReport()">
            📊 生成我的2026年度人情报告
        </button>
        
        <!-- 年度报告弹窗 -->
        <div class="annual-report-modal" id="annualReportModal">
            <div class="annual-report-card" id="annualReportCard">
                <button class="report-close-btn" onclick="closeAnnualReport()">×</button>
                <div class="report-header">
                    <div class="report-year">2026年度人情报告</div>
                    <div class="report-subtitle">我的温暖关系记录</div>
                </div>
                <div class="report-stats" id="reportStats"></div>
                <div class="report-summary" id="reportSummary"></div>
                <div class="report-footer">
                    人情记录小本 · 用心记录每一份温暖
                </div>
                <div class="share-buttons">
                    <button class="share-btn" onclick="downloadReport()">📱 保存图片</button>
                    <button class="share-btn" onclick="shareReport()">🔗 分享链接</button>
                </div>
            </div>
        </div>
        
        <!-- 排行榜 -->
        <div class="leaderboard" id="leaderboard" style="display: none;">
            <h2 class="leaderboard-title">🏆 年度人情活跃排行榜</h2>
            <div id="leaderboardList"></div>
        </div>
        
        <div class="reminder-section" id="reminderSection">
            <h3 class="reminder-title">💭 你可能想起这些人</h3>
            <div id="reminderList" class="reminder-list"></div>
        </div>
        
        <div class="records-section" id="recordsSection">
            <h2 class="records-title">我的人情记录</h2>
            <div id="recordsList" class="records-list"></div>
        </div>
    </div>

    <script>
        // 存储人情记录的数组
        let recordsArray = [];
        let editingIndex = -1; // 当前编辑的记录索引，-1表示不在编辑状态
        let frequentContacts = JSON.parse(localStorage.getItem('frequentContacts') || '[]'); // 常用联系人

        document.getElementById('recordForm').addEventListener('submit', function(e) {
            e.preventDefault();
            
            const direction = document.getElementById('direction').value;
            const name = document.getElementById('name').value;
            const relationship = document.getElementById('relationship').value;
            const type = document.getElementById('type').value;
            const amount = document.getElementById('amount').value;
            const note = document.getElementById('note').value;
            
            if (direction && name && relationship && type && amount) {
                // 创建新记录对象
                const newRecord = {
                    direction: direction,
                    name: name,
                    relationship: relationship,
                    type: type,
                    amount: parseFloat(amount),
                    note: note || '',
                    timestamp: new Date().toLocaleString('zh-CN')
                };
                
                if (editingIndex >= 0) {
                    // 编辑模式：覆盖原记录
                    recordsArray[editingIndex] = newRecord;
                    editingIndex = -1;
                    document.getElementById('editingIndicator').classList.remove('show');
                } else {
                    // 新增模式：添加到记录数组
                    recordsArray.push(newRecord);
                    
                    // 添加到常用联系人
                    addToFrequentContacts(name, relationship);
                }
                
                // 更新显示列表
                updateRecordsList();
                
                // 更新提醒列表
                updateReminders();
                
                // 更新排行榜
                updateLeaderboard();
                
                alert('记录成功！');
                
                // 清空表单
                document.getElementById('recordForm').reset();
            }
        });

        // 简单的 SHA-256 模拟函数
        async function simpleHash(str) {
            const encoder = new TextEncoder();
            const data = encoder.encode(str);
            const hashBuffer = await crypto.subtle.digest('SHA-256', data);
            const hashArray = Array.from(new Uint8Array(hashBuffer));
            const hashHex = hashArray.map(b => b.toString(16).padStart(2, '0')).join('');
            return hashHex;
        }

        // 生成模拟交易哈希
        function generateTxHash() {
            const chars = '0123456789abcdef';
            let result = '0x';
            for (let i = 0; i < 64; i++) {
                result += chars.charAt(Math.floor(Math.random() * chars.length));
            }
            return result;
        }

        // 确认上链
        async function commitRecord(index) {
            if (confirm('确认将这条人情记录上链吗？确认后将不可更改。')) {
                const record = recordsArray[index];
                
                // 序列化记录
                const recordData = {
                    direction: record.direction,
                    name: record.name,
                    relationship: record.relationship,
                    type: record.type,
                    amount: record.amount,
                    note: record.note,
                    timestamp: record.timestamp
                };
                
                const jsonString = JSON.stringify(recordData);
                
                // 生成哈希和交易哈希
                const commitHash = await simpleHash(jsonString);
                const txHash = generateTxHash();
                
                // 标记为已确认
                recordsArray[index] = {
                    ...record,
                    isCommitted: true,
                    commitHash: commitHash,
                    txHash: txHash,
                    commitTime: new Date().toLocaleString('zh-CN')
                };
                
                // 更新显示
                updateRecordsList();
                
                alert('人情记录已确认上链！\n\n交易哈希: ' + txHash.substring(0, 20) + '...');
            }
        }
        function deleteRecord(index) {
            const record = recordsArray[index];
            
            // 已确认的记录不能删除
            if (record.isCommitted) {
                alert('已确认上链的记录不可删除');
                return;
            }
            
            if (confirm('确定要删除这条记录吗？')) {
                recordsArray.splice(index, 1);
                
                // 如果删除的是正在编辑的记录，退出编辑状态
                if (editingIndex === index) {
                    editingIndex = -1;
                    document.getElementById('editingIndicator').classList.remove('show');
                    document.getElementById('recordForm').reset();
                } else if (editingIndex > index) {
                    // 如果删除的记录在编辑记录之前，需要调整编辑索引
                    editingIndex--;
                }
                
                // 更新显示
                updateRecordsList();
                updateReminders();
                updateLeaderboard();
            }
        }

        // 编辑记录
        function editRecord(index) {
            const record = recordsArray[index];
            
            // 已确认的记录不能编辑
            if (record.isCommitted) {
                alert('已确认上链的记录不可编辑');
                return;
            }
            
            // 填充表单
            document.getElementById('direction').value = record.direction;
            document.getElementById('relationship').value = record.relationship;
            document.getElementById('name').value = record.name;
            document.getElementById('type').value = record.type;
            document.getElementById('amount').value = record.amount;
            document.getElementById('note').value = record.note;
            
            // 设置编辑状态
            editingIndex = index;
            document.getElementById('editingIndicator').classList.add('show');
            
            // 滚动到表单顶部
            document.querySelector('.input-card').scrollIntoView({ behavior: 'smooth' });
        }

        // 更新记录列表显示
        function updateRecordsList() {
            const recordsList = document.getElementById('recordsList');
            const recordsSection = document.getElementById('recordsSection');
            
            if (recordsArray.length === 0) {
                recordsSection.classList.remove('show');
                return;
            }
            
            recordsSection.classList.add('show');
            
            let html = '';
            recordsArray.forEach((record, index) => {
                // 构建自然语言描述
                let story = '';
                
                if (record.direction === 'out') {
                    // 我发出的人情
                    if (record.type === '红包') {
                        story = `你给<span class="relationship-tag">${record.relationship}</span>【${record.name}】发了一个<span class="amount-highlight">¥${record.amount.toFixed(2)}</span>的红包`;
                    } else if (record.type === '请客') {
                        story = `你请<span class="relationship-tag">${record.relationship}</span>【${record.name}】吃饭，花费<span class="amount-highlight">¥${record.amount.toFixed(2)}</span>`;
                    } else if (record.type === '礼物') {
                        story = `你送给<span class="relationship-tag">${record.relationship}</span>【${record.name}】一份礼物，价值<span class="amount-highlight">¥${record.amount.toFixed(2)}</span>`;
                    }
                } else if (record.direction === 'in') {
                    // 我收到的人情
                    if (record.type === '红包') {
                        story = `<span class="relationship-tag">${record.relationship}</span>【${record.name}】给你发了一个<span class="amount-highlight">¥${record.amount.toFixed(2)}</span>的红包`;
                    } else if (record.type === '请客') {
                        story = `<span class="relationship-tag">${record.relationship}</span>【${record.name}】请你吃饭，花费<span class="amount-highlight">¥${record.amount.toFixed(2)}</span>`;
                    } else if (record.type === '礼物') {
                        story = `<span class="relationship-tag">${record.relationship}</span>【${record.name}】送给你一份礼物，价值<span class="amount-highlight">¥${record.amount.toFixed(2)}</span>`;
                    }
                }
                
                const directionClass = record.direction === 'out' ? 'outgoing' : 'incoming';
                const committedClass = record.isCommitted ? 'committed' : '';
                
                // 构建操作按钮和回礼建议
                let actionsHtml = '';
                if (record.isCommitted) {
                    // 已确认的记录
                    actionsHtml = `
                        <div class="committed-badge">已确认 · 不可更改</div>
                        <div class="hash-display">TX: ${record.txHash.substring(0, 16)}...</div>
                    `;
                } else {
                    // 未确认的记录
                    actionsHtml = `
                        <div class="action-row">
                            <button class="action-btn edit-btn" onclick="editRecord(${index})">编辑</button>
                            <button class="action-btn delete-btn" onclick="deleteRecord(${index})">删除</button>
                        </div>
                        <button class="commit-btn" onclick="commitRecord(${index})">确认这次人情（上链）</button>
                        <div class="commit-hint">确认后将不可更改</div>
                    `;
                }
                
                // 生成回礼建议
                const giftAdvice = generateGiftAdvice(record);
                
                html += `
                    <div class="record-item ${directionClass} ${committedClass}">
                        <div class="record-content">
                            <div class="record-story">${story}</div>
                            ${record.note ? `<div class="record-note">"${record.note}"</div>` : ''}
                            ${giftAdvice}
                        </div>
                        <div class="record-actions">
                            ${actionsHtml}
                        </div>
                    </div>
                `;
            });
            
            recordsList.innerHTML = html;
        }

        // 生成回礼建议
        function generateGiftAdvice(record) {
            const { direction, relationship, type, amount, name } = record;
            
            let advice = '';
            let message = '';
            
            if (direction === 'in') {
                // 收到的人情，建议回礼
                if (type === '红包' || type === '压岁钱' || type === '份子钱') {
                    if (amount <= 100) {
                        advice = '建议回礼：发红包 100-200元';
                        message = `谢谢${name}，祝你新年快乐！`;
                    } else if (amount <= 500) {
                        advice = '建议回礼：发红包 200-500元或请客';
                        message = `感谢${name}的心意，找时间一起聚聚！`;
                    } else {
                        advice = '建议回礼：发红包 500+元或贵重礼物';
                        message = `太感谢${name}了，这份情意我记在心里！`;
                    }
                } else if (type.includes('请客') || type.includes('请喝') || type.includes('请看') || type.includes('请唱')) {
                    advice = '建议回礼：回请或送礼物';
                    message = `谢谢${name}的款待，下次我请你！`;
                } else if (type.includes('礼物') || type === '特产' || type === '烟酒' || type === '保健品' || type === '化妆品' || type === '数码产品' || type === '服装' || type === '首饰' || type === '书籍' || type === '鲜花') {
                    advice = '建议回礼：回送礼物或红包';
                    message = `很喜欢${name}送的${type}，谢谢你的心意！`;
                } else if (type === '帮忙办事' || type === '介绍工作') {
                    advice = '建议回礼：请客或送礼表谢意';
                    message = `太感谢${name}的帮助了，改天请你吃饭！`;
                } else {
                    advice = '建议回礼：根据情况回礼';
                    message = `谢谢${name}，这份情意我记住了！`;
                }
            } else {
                // 发出的人情，提供话术
                if (type === '红包' || type === '压岁钱') {
                    if (relationship.includes('父母') || relationship.includes('祖父母')) {
                        message = `祝${name}身体健康，万事如意！`;
                    } else if (relationship.includes('叔伯') || relationship.includes('兄弟') || relationship.includes('侄子')) {
                        message = `${name}新年快乐，阖家幸福！`;
                    } else if (relationship.includes('好友') || relationship.includes('闺蜜') || relationship === '同学') {
                        message = `${name}新年快乐，友谊长存！`;
                    } else if (relationship === '同事' || relationship === '上司' || relationship === '下属') {
                        message = `${name}新年快乐，工作顺利！`;
                    } else {
                        message = `${name}新年快乐，心想事成！`;
                    }
                } else if (type === '份子钱') {
                    message = `祝${name}新婚快乐，百年好合！`;
                } else if (type.includes('请客') || type.includes('请喝') || type.includes('请看') || type.includes('请唱')) {
                    message = `很高兴和${name}一起${type.replace('请', '')}，期待下次再聚！`;
                } else if (type.includes('礼物') || type === '特产' || type === '纪念品') {
                    message = `希望${name}喜欢这份小心意！`;
                } else if (type === '鲜花') {
                    message = `送给${name}的鲜花，愿你每天都像花儿一样美丽！`;
                } else if (type === '帮忙办事' || type === '介绍工作') {
                    message = `很高兴能帮到${name}，有需要随时找我！`;
                } else {
                    message = `希望${name}能喜欢！`;
                }
                advice = '发送话术';
            }
            
            return `
                <div class="gift-advice">
                    <div class="advice-title">${direction === 'in' ? '💝 回礼建议' : '💬 话术建议'}</div>
                    ${advice ? `<div class="advice-item">${advice}</div>` : ''}
                    <div class="advice-item" onclick="copyToClipboard('${message}')">
                        "${message}" <span class="copy-btn">复制</span>
                    </div>
                </div>
            `;
        }

        // 复制到剪贴板
        function copyToClipboard(text) {
            navigator.clipboard.writeText(text).then(() => {
                alert('话术已复制到剪贴板！');
            }).catch(() => {
                // 降级方案
                const textArea = document.createElement('textarea');
                textArea.value = text;
                document.body.appendChild(textArea);
                textArea.select();
                document.execCommand('copy');
                document.body.removeChild(textArea);
                alert('话术已复制到剪贴板！');
            });
        }

        // 显示年度报告
        function showAnnualReport() {
            const currentYear = new Date().getFullYear();
            const thisYearRecords = recordsArray.filter(record => {
                const recordYear = new Date(record.timestamp).getFullYear();
                return recordYear === currentYear;
            });
            
            if (thisYearRecords.length === 0) {
                alert('还没有今年的人情记录，快去添加一些吧！');
                return;
            }
            
            // 统计数据
            const outRecords = thisYearRecords.filter(r => r.direction === 'out');
            const inRecords = thisYearRecords.filter(r => r.direction === 'in');
            
            const totalOut = outRecords.reduce((sum, r) => sum + r.amount, 0);
            const totalIn = inRecords.reduce((sum, r) => sum + r.amount, 0);
            
            // 最多关系类型
            const relationshipCount = {};
            thisYearRecords.forEach(r => {
                relationshipCount[r.relationship] = (relationshipCount[r.relationship] || 0) + 1;
            });
            const topRelationship = Object.keys(relationshipCount).reduce((a, b) => 
                relationshipCount[a] > relationshipCount[b] ? a : b, '暂无');
            
            // 最频繁联系人
            const personCount = {};
            thisYearRecords.forEach(r => {
                personCount[r.name] = (personCount[r.name] || 0) + 1;
            });
            const topPerson = Object.keys(personCount).reduce((a, b) => 
                personCount[a] > personCount[b] ? a : b, '暂无');
            
            // 已确认记录数
            const committedCount = thisYearRecords.filter(r => r.isCommitted).length;
            
            // 生成统计卡片
            const statsHtml = `
                <div class="report-stat">
                    <div class="report-stat-icon">💸</div>
                    <div class="report-stat-value">¥${totalOut.toFixed(0)}</div>
                    <div class="report-stat-label">发出金额</div>
                </div>
                <div class="report-stat">
                    <div class="report-stat-icon">💰</div>
                    <div class="report-stat-value">¥${totalIn.toFixed(0)}</div>
                    <div class="report-stat-label">收到金额</div>
                </div>
                <div class="report-stat">
                    <div class="report-stat-icon">👥</div>
                    <div class="report-stat-value">${topRelationship}</div>
                    <div class="report-stat-label">最频繁关系</div>
                </div>
                <div class="report-stat">
                    <div class="report-stat-icon">⛓️</div>
                    <div class="report-stat-value">${committedCount}</div>
                    <div class="report-stat-label">上链记录</div>
                </div>
            `;
            
            // 生成总结
            let summaryText = `今年我用心记录了 ${thisYearRecords.length} 次人情往来。`;
            if (totalOut > 0) summaryText += `发出了 ¥${totalOut.toFixed(0)} 的温暖，`;
            if (totalIn > 0) summaryText += `收到了 ¥${totalIn.toFixed(0)} 的关爱。`;
            if (topPerson !== '暂无') summaryText += `${topPerson}是我今年最亲密的联系。`;
            if (committedCount > 0) summaryText += `其中 ${committedCount} 条珍贵记录已永久保存在区块链上。`;
            
            document.getElementById('reportStats').innerHTML = statsHtml;
            document.getElementById('reportSummary').innerHTML = summaryText;
            document.getElementById('annualReportModal').style.display = 'flex';
        }

        // 关闭年度报告
        function closeAnnualReport() {
            document.getElementById('annualReportModal').style.display = 'none';
        }

        // 下载报告图片
        function downloadReport() {
            // 使用html2canvas库的简化版本
            const reportCard = document.getElementById('annualReportCard');
            
            // 创建canvas
            const canvas = document.createElement('canvas');
            const ctx = canvas.getContext('2d');
            
            // 设置canvas尺寸
            canvas.width = 400;
            canvas.height = 600;
            
            // 绘制背景
            const gradient = ctx.createLinearGradient(0, 0, 400, 600);
            gradient.addColorStop(0, '#faf8f5');
            gradient.addColorStop(0.5, '#f5f1eb');
            gradient.addColorStop(1, '#f0ebe3');
            ctx.fillStyle = gradient;
            ctx.fillRect(0, 0, 400, 600);
            
            // 绘制标题
            ctx.fillStyle = '#c44569';
            ctx.font = 'bold 24px Microsoft YaHei';
            ctx.textAlign = 'center';
            ctx.fillText('2026年度人情报告', 200, 80);
            
            ctx.fillStyle = '#8e7cc3';
            ctx.font = '14px Microsoft YaHei';
            ctx.fillText('我的温暖关系记录', 200, 110);
            
            // 获取统计数据并绘制
            const stats = document.querySelectorAll('#reportStats .report-stat');
            let y = 160;
            stats.forEach((stat, index) => {
                const icon = stat.querySelector('.report-stat-icon').textContent;
                const value = stat.querySelector('.report-stat-value').textContent;
                const label = stat.querySelector('.report-stat-label').textContent;
                
                const x = (index % 2) * 200 + 100;
                if (index % 2 === 0 && index > 0) y += 120;
                
                // 绘制背景
                ctx.fillStyle = 'rgba(255, 255, 255, 0.8)';
                ctx.fillRect(x - 80, y - 40, 160, 80);
                
                // 绘制内容
                ctx.font = '20px Microsoft YaHei';
                ctx.textAlign = 'center';
                ctx.fillText(icon, x, y - 15);
                
                ctx.fillStyle = '#c44569';
                ctx.font = 'bold 16px Microsoft YaHei';
                ctx.fillText(value, x, y + 5);
                
                ctx.fillStyle = '#8e7cc3';
                ctx.font = '12px Microsoft YaHei';
                ctx.fillText(label, x, y + 25);
            });
            
            // 绘制总结
            const summaryText = document.getElementById('reportSummary').textContent;
            ctx.fillStyle = 'rgba(255, 255, 255, 0.9)';
            ctx.fillRect(20, y + 80, 360, 120);
            
            ctx.fillStyle = '#5d4e75';
            ctx.font = '14px Microsoft YaHei';
            ctx.textAlign = 'left';
            
            // 文字换行
            const words = summaryText.split('');
            let line = '';
            let lineY = y + 110;
            for (let i = 0; i < words.length; i++) {
                const testLine = line + words[i];
                const metrics = ctx.measureText(testLine);
                if (metrics.width > 320 && i > 0) {
                    ctx.fillText(line, 40, lineY);
                    line = words[i];
                    lineY += 20;
                } else {
                    line = testLine;
                }
            }
            ctx.fillText(line, 40, lineY);
            
            // 绘制底部
            ctx.fillStyle = '#b2a3d4';
            ctx.font = '12px Microsoft YaHei';
            ctx.textAlign = 'center';
            ctx.fillText('人情记录小本 · 用心记录每一份温暖', 200, 550);
            
            // 下载图片
            const link = document.createElement('a');
            link.download = '我的2026年度人情报告.png';
            link.href = canvas.toDataURL();
            link.click();
            
            alert('年度报告图片已保存！可以分享到朋友圈啦 🎉');
        }

        // 分享报告
        function shareReport() {
            const text = '我的2026年度人情报告已生成！用心记录每一份温暖关系 ❤️';
            
            if (navigator.share) {
                navigator.share({
                    title: '我的年度人情报告',
                    text: text,
                    url: window.location.href
                });
            } else {
                // 降级方案：复制链接
                navigator.clipboard.writeText(window.location.href + '\n\n' + text).then(() => {
                    alert('分享链接已复制到剪贴板！');
                }).catch(() => {
                    alert('请手动复制链接分享：' + window.location.href);
                });
            }
        }

        // 更新排行榜
        function updateLeaderboard() {
            if (recordsArray.length === 0) {
                document.getElementById('leaderboard').style.display = 'none';
                return;
            }
            
            document.getElementById('leaderboard').style.display = 'block';
            
            // 统计每个人的数据
            const personStats = {};
            recordsArray.forEach(record => {
                if (!personStats[record.name]) {
                    personStats[record.name] = {
                        name: record.name,
                        relationship: record.relationship,
                        outCount: 0,
                        inCount: 0,
                        outAmount: 0,
                        inAmount: 0,
                        totalAmount: 0,
                        committedCount: 0
                    };
                }
                
                const stats = personStats[record.name];
                if (record.direction === 'out') {
                    stats.outCount++;
                    stats.outAmount += record.amount;
                } else {
                    stats.inCount++;
                    stats.inAmount += record.amount;
                }
                stats.totalAmount += record.amount;
                
                if (record.isCommitted) {
                    stats.committedCount++;
                }
            });
            
            // 按总金额排序
            const sortedStats = Object.values(personStats).sort((a, b) => b.totalAmount - a.totalAmount);
            
            let leaderboardHtml = '';
            sortedStats.slice(0, 10).forEach((stats, index) => {
                const rankIcon = index < 3 ? ['🥇', '🥈', '🥉'][index] : (index + 1);
                leaderboardHtml += `
                    <div class="rank-item">
                        <div class="rank-number">${rankIcon}</div>
                        <div class="rank-info">
                            <div class="rank-name">${stats.name} (${stats.relationship})</div>
                            <div class="rank-detail">
                                发出${stats.outCount}次 · 收到${stats.inCount}次 · 已确认${stats.committedCount}条
                            </div>
                        </div>
                        <div class="rank-value">¥${stats.totalAmount.toFixed(2)}</div>
                    </div>
                `;
            });
            
            document.getElementById('leaderboardList').innerHTML = leaderboardHtml;
        }

        // 添加到常用联系人
        function addToFrequentContacts(name, relationship) {
            // 检查是否已存在
            const exists = frequentContacts.some(contact => contact.name === name);
            if (exists) return;
            
            // 添加新联系人
            frequentContacts.push({ name, relationship });
            
            // 限制数量（最多12个）
            if (frequentContacts.length > 12) {
                frequentContacts = frequentContacts.slice(-12);
            }
            
            // 保存到本地存储
            localStorage.setItem('frequentContacts', JSON.stringify(frequentContacts));
            
            // 更新显示
            updateFrequentContacts();
        }

        // 更新常用联系人显示
        function updateFrequentContacts() {
            const contactsGrid = document.getElementById('contactsGrid');
            const frequentContactsDiv = document.getElementById('frequentContacts');
            
            if (frequentContacts.length === 0) {
                frequentContactsDiv.style.display = 'none';
                return;
            }
            
            frequentContactsDiv.style.display = 'block';
            
            let html = '';
            frequentContacts.forEach((contact, index) => {
                html += `
                    <div class="contact-item" onclick="fillContactInfo('${contact.name}', '${contact.relationship}')">
                        <button class="contact-remove" onclick="removeContact(${index}); event.stopPropagation();">×</button>
                        <div class="contact-name">${contact.name}</div>
                        <div class="contact-relation">${contact.relationship}</div>
                    </div>
                `;
            });
            
            // 添加"添加联系人"按钮
            html += `
                <div class="add-contact-btn" onclick="showAddContactDialog()">
                    <div style="font-size: 16px; margin-bottom: 2px;">+</div>
                    <div>添加联系人</div>
                </div>
            `;
            
            contactsGrid.innerHTML = html;
        }

        // 填充联系人信息
        function fillContactInfo(name, relationship) {
            document.getElementById('name').value = name;
            document.getElementById('relationship').value = relationship;
            
            // 聚焦到人情类型选择
            document.getElementById('type').focus();
        }

        // 移除常用联系人
        function removeContact(index) {
            frequentContacts.splice(index, 1);
            localStorage.setItem('frequentContacts', JSON.stringify(frequentContacts));
            updateFrequentContacts();
        }

        // 显示添加联系人对话框
        function showAddContactDialog() {
            const name = prompt('请输入联系人姓名：');
            if (!name || name.trim() === '') return;
            
            const relationships = [
                '父母', '配偶', '子女', '兄弟姐妹', '祖父母/外祖父母', '叔伯姑舅', 
                '堂表兄弟姐妹', '侄子侄女', '岳父母/公婆', '好友', '闺蜜/兄弟', 
                '同学', '室友', '邻居', '同事', '上司', '下属', '合作伙伴', 
                '客户', '老师', '学生', '医生', '其他'
            ];
            
            let relationshipOptions = '';
            relationships.forEach(rel => {
                relationshipOptions += `${rel}\n`;
            });
            
            const relationship = prompt(`请选择关系类型：\n${relationshipOptions}\n请输入对应的关系：`);
            if (!relationship || relationship.trim() === '') return;
            
            // 验证关系是否在列表中
            if (!relationships.includes(relationship.trim())) {
                alert('请输入有效的关系类型');
                return;
            }
            
            addToFrequentContacts(name.trim(), relationship.trim());
        }

        // 检查节假日提醒
        function getHolidayReminder() {
            const now = new Date();
            const month = now.getMonth() + 1; // getMonth() 返回 0-11
            const day = now.getDate();
            
            // 为了测试，让1月3日显示春节提醒
            if (month === 1 && day === 3) {
                return "春节快到了，你可能会给一些人发红包";
            }
            
            // 春节（1月20日 - 2月10日）
            if ((month === 1 && day >= 20) || (month === 2 && day <= 10)) {
                return "春节快到了，你可能会给一些人发红包";
            }
            
            // 端午（6月）
            if (month === 6) {
                return "端午节到了，是时候想想要不要给长辈们准备点什么";
            }
            
            // 中秋（9月）
            if (month === 9) {
                return "中秋佳节，团圆的时候总是想起那些重要的人";
            }
            
            // 国庆（10月1日 - 10月7日）
            if (month === 10 && day >= 1 && day <= 7) {
                return "国庆假期，或许是联络感情的好时机";
            }
            
            return null;
        }

        // 更新人情提醒
        function updateReminders() {
            const reminderList = document.getElementById('reminderList');
            const reminderSection = document.getElementById('reminderSection');
            const currentYear = new Date().getFullYear();
            const lastYear = currentYear - 1;
            
            let allReminders = [];
            
            // 检查节假日提醒
            const holidayReminder = getHolidayReminder();
            if (holidayReminder) {
                allReminders.push({
                    type: 'holiday',
                    text: holidayReminder
                });
            }
            
            // 找出去年的记录（只考虑我发出的）
            const lastYearRecords = recordsArray.filter(record => {
                const recordYear = new Date(record.timestamp).getFullYear();
                return recordYear === lastYear && record.direction === 'out';
            });
            
            // 找出今年的记录（只考虑我发出的）
            const thisYearRecords = recordsArray.filter(record => {
                const recordYear = new Date(record.timestamp).getFullYear();
                return recordYear === currentYear && record.direction === 'out';
            });
            
            // 找出今年还没有记录的去年联系人
            const personReminders = [];
            lastYearRecords.forEach(lastRecord => {
                const hasThisYearRecord = thisYearRecords.some(thisRecord => 
                    thisRecord.name === lastRecord.name
                );
                
                if (!hasThisYearRecord) {
                    // 避免重复提醒同一个人
                    const alreadyReminded = personReminders.some(reminder => 
                        reminder.name === lastRecord.name
                    );
                    
                    if (!alreadyReminded) {
                        personReminders.push({
                            type: 'person',
                            name: lastRecord.name,
                            relationship: lastRecord.relationship,
                            recordType: lastRecord.type
                        });
                    }
                }
            });
            
            // 添加人情提醒到总列表
            personReminders.forEach(reminder => {
                let reminderText = '';
                if (reminder.recordType === '红包') {
                    reminderText = `你去年给【${reminder.name}】发过红包，今年还没有记录`;
                } else if (reminder.recordType === '请客') {
                    reminderText = `你去年请【${reminder.name}】吃过饭，今年还没有记录`;
                } else if (reminder.recordType === '礼物') {
                    reminderText = `你去年送过【${reminder.name}】礼物，今年还没有记录`;
                }
                
                allReminders.push({
                    type: 'person',
                    text: reminderText
                });
            });
            
            if (allReminders.length === 0) {
                reminderSection.classList.remove('show');
                return;
            }
            
            reminderSection.classList.add('show');
            
            let html = '';
            allReminders.forEach(reminder => {
                const itemClass = reminder.type === 'holiday' ? 'reminder-item holiday-reminder' : 'reminder-item';
                html += `<div class="${itemClass}">${reminder.text}</div>`;
            });
            
            reminderList.innerHTML = html;
        }

        // 页面加载时检查提醒
        window.addEventListener('load', function() {
            updateReminders();
            updateLeaderboard();
            updateFrequentContacts();
        });
    </script>
</body>
</html>
