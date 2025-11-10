
<!DOCTYPE html>
<html lang="zh-CN">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>私人支付系统</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
        }
        
        body {
            background: linear-gradient(135deg, #f5f7fa 0%, #c3cfe2 100%);
            min-height: 100vh;
            display: flex;
            justify-content: center;
            align-items: center;
            padding: 20px;
        }
        
        .container {
            max-width: 500px;
            width: 100%;
            background: white;
            border-radius: 12px;
            box-shadow: 0 10px 30px rgba(0, 0, 0, 0.1);
            overflow: hidden;
        }
        
        .header {
            background: linear-gradient(135deg, #2c3e50 0%, #3498db 100%);
            color: white;
            padding: 25px 30px;
            text-align: center;
        }
        
        .header h1 {
            font-size: 24px;
            margin-bottom: 5px;
        }
        
        .header p {
            opacity: 0.8;
            font-size: 14px;
        }
        
        .payment-form {
            padding: 30px;
        }
        
        .form-group {
            margin-bottom: 20px;
        }
        
        label {
            display: block;
            margin-bottom: 8px;
            font-weight: 500;
            color: #2c3e50;
        }
        
        input, select {
            width: 100%;
            padding: 12px 15px;
            border: 1px solid #ddd;
            border-radius: 6px;
            font-size: 16px;
            transition: all 0.3s;
        }
        
        input:focus, select:focus {
            outline: none;
            border-color: #3498db;
            box-shadow: 0 0 0 2px rgba(52, 152, 219, 0.2);
        }
        
        .amount-input {
            position: relative;
        }
        
        .amount-input::before {
            content: "¥";
            position: absolute;
            left: 15px;
            top: 50%;
            transform: translateY(-50%);
            color: #7f8c8d;
        }
        
        .amount-input input {
            padding-left: 30px;
        }
        
        .btn {
            display: block;
            width: 100%;
            padding: 14px;
            background: linear-gradient(135deg, #3498db 0%, #2980b9 100%);
            color: white;
            border: none;
            border-radius: 6px;
            font-size: 16px;
            font-weight: 600;
            cursor: pointer;
            transition: all 0.3s;
        }
        
        .btn:hover {
            background: linear-gradient(135deg, #2980b9 0%, #3498db 100%);
            transform: translateY(-2px);
            box-shadow: 0 5px 15px rgba(52, 152, 219, 0.4);
        }
        
        .security-notice {
            background: #f8f9fa;
            border-left: 4px solid #3498db;
            padding: 15px;
            margin-top: 25px;
            border-radius: 0 6px 6px 0;
            font-size: 14px;
            color: #7f8c8d;
        }
        
        .payment-methods {
            display: flex;
            gap: 10px;
            margin-bottom: 20px;
        }
        
        .payment-method {
            flex: 1;
            text-align: center;
            padding: 10px;
            border: 1px solid #ddd;
            border-radius: 6px;
            cursor: pointer;
            transition: all 0.3s;
        }
        
        .payment-method.active {
            border-color: #3498db;
            background-color: rgba(52, 152, 219, 0.05);
        }
        
        .payment-method i {
            font-size: 24px;
            margin-bottom: 5px;
            display: block;
        }
        
        .loader {
            display: none;
            text-align: center;
            margin-top: 15px;
        }
        
        .loader .spinner {
            border: 4px solid rgba(52, 152, 219, 0.2);
            border-radius: 50%;
            border-top: 4px solid #3498db;
            width: 40px;
            height: 40px;
            animation: spin 1s linear infinite;
            margin: 0 auto 10px;
        }
        
        @keyframes spin {
            0% { transform: rotate(0deg); }
            100% { transform: rotate(360deg); }
        }
        
        @media (max-width: 480px) {
            .container {
                max-width: 100%;
            }
            
            .header, .payment-form {
                padding: 20px;
            }
        }
    </style>
</head>
<body>
    <div class="container">
        <div class="header">
            <h1>私人支付系统</h1>
            <p>安全快捷的支付体验</p>
        </div>
        
        <form id="paymentForm" class="payment-form">
            <div class="form-group">
                <label for="amount">支付金额</label>
                <div class="amount-input">
                    <input type="number" id="amount" name="amount" min="0.01" step="0.01" placeholder="0.00" required>
                </div>
            </div>
            
            <div class="form-group">
                <label for="name">商品名称</label>
                <input type="text" id="name" name="name" placeholder="请输入商品名称" required>
            </div>
            
            <div class="form-group">
                <label>支付方式</label>
                <div class="payment-methods">
                    <div class="payment-method active" data-type="alipay">
                        <i>支</i>
                        <span>支付宝</span>
                    </div>
                    <div class="payment-method" data-type="wxpay">
                        <i>微</i>
                        <span>微信支付</span>
                    </div>
                </div>
                <input type="hidden" id="type" name="type" value="alipay">
            </div>
            
            <button type="submit" class="btn">立即支付</button>
            
            <div class="loader">
                <div class="spinner"></div>
                <p>正在连接支付网关，请稍候...</p>
            </div>
            
            <div class="security-notice">
                <p>您的支付信息将通过安全加密通道传输，我们不会存储您的任何敏感信息。</p>
            </div>
        </form>
    </div>

    <script>
        document.addEventListener('DOMContentLoaded', function() {
            // 支付方式选择
            const paymentMethods = document.querySelectorAll('.payment-method');
            const typeInput = document.getElementById('type');
            
            paymentMethods.forEach(method => {
                method.addEventListener('click', function() {
                    paymentMethods.forEach(m => m.classList.remove('active'));
                    this.classList.add('active');
                    typeInput.value = this.getAttribute('data-type');
                });
            });
            
            // 表单提交
            const paymentForm = document.getElementById('paymentForm');
            const loader = document.querySelector('.loader');
            
            paymentForm.addEventListener('submit', function(e) {
                e.preventDefault();
                
                // 显示加载动画
                loader.style.display = 'block';
                
                // 获取表单数据
                const formData = new FormData(this);
                const amount = formData.get('amount');
                const name = formData.get('name');
                const type = formData.get('type');
                
                // 生成订单号
                const outTradeNo = 'ORDER_' + Date.now() + '_' + Math.random().toString(36).substr(2, 9);
                
                // 支付参数
                const params = {
                    pid: '131517535',
                    type: type,
                    out_trade_no: outTradeNo,
                    notify_url: window.location.origin + '/notify.php',
                    return_url: window.location.origin + '/return.php',
                    name: name,
                    money: amount,
                    sign: generateSign({
                        pid: '131517535',
                        type: type,
                        out_trade_no: outTradeNo,
                        notify_url: window.location.origin + '/notify.php',
                        return_url: window.location.origin + '/return.php',
                        name: name,
                        money: amount
                    }),
                    sign_type: 'MD5'
                };
                
                // 使用GET方式跳转，避免宝塔防火墙拦截
                setTimeout(() => {
                    const queryString = Object.keys(params).map(key => 
                        encodeURIComponent(key) + '=' + encodeURIComponent(params[key])
                    ).join('&');
                    
                    window.location.href = 'https://2a.mazhifupay.com/submit.php?' + queryString;
                }, 1000);
            });
            
            // 生成签名
            function generateSign(params) {
                // 按参数名排序
                const keys = Object.keys(params).sort();
                let signStr = '';
                
                keys.forEach(key => {
                    if (params[key] !== '' && key !== 'sign' && key !== 'sign_type') {
                        signStr += key + '=' + params[key] + '&';
                    }
                });
                
                // 去掉最后一个&，并加上密钥
                signStr = signStr.substring(0, signStr.length - 1) + '6K1yVk6M16BK72Ms2ZB8wEyM020bZxK2';
                
                // 计算MD5
                return md5(signStr);
            }
            
            // 简单的MD5函数实现
            function md5(inputString) {
                let hc = "0123456789abcdef";
                function rh(n) {
                    let j, s = "";
                    for (j = 0; j <= 3; j++) 
                        s += hc.charAt((n >> (j * 8 + 4)) & 0x0F) + hc.charAt((n >> (j * 8)) & 0x0F);
                    return s;
                }
                function ad(x, y) {
                    let l = (x & 0xFFFF) + (y & 0xFFFF);
                    let m = (x >> 16) + (y >> 16) + (l >> 16);
                    return (m << 16) | (l & 0xFFFF);
                }
                function rl(n, c) {
                    return (n << c) | (n >>> (32 - c));
                }
                function cm(q, a, b, x, s, t) {
                    return ad(rl(ad(ad(a, q), ad(x, t)), s), b);
                }
                function ff(a, b, c, d, x, s, t) {
                    return cm((b & c) | ((~b) & d), a, b, x, s, t);
                }
                function gg(a, b, c, d, x, s, t) {
                    return cm((b & d) | (c & (~d)), a, b, x, s, t);
                }
                function hh(a, b, c, d, x, s, t) {
                    return cm(b ^ c ^ d, a, b, x, s, t);
                }
                function ii(a, b, c, d, x, s, t) {
                    return cm(c ^ (b | (~d)), a, b, x, s, t);
                }
                function sb(x) {
                    let i;
                    let nblk = ((x.length + 8) >> 6) + 1;
                    let blks = new Array(nblk * 16);
                    for (i = 0; i < nblk * 16; i++) blks[i] = 0;
                    for (i = 0; i < x.length; i++)
                        blks[i >> 2] |= x.charCodeAt(i) << ((i % 4) * 8);
                    blks[i >> 2] |= 0x80 << ((i % 4) * 8);
                    blks[nblk * 16 - 2] = x.length * 8;
                    return blks;
                }
                
                let i, x = sb(inputString);
                let a = 1732584193;
                let b = -271733879;
                let c = -1732584194;
                let d = 271733878;
                
                for (i = 0; i < x.length; i += 16) {
                    let olda = a;
                    let oldb = b;
                    let oldc = c;
                    let oldd = d;
                    
                    a = ff(a, b, c, d, x[i+0], 7, -680876936);
                    d = ff(d, a, b, c, x[i+1], 12, -389564586);
                    c = ff(c, d, a, b, x[i+2], 17, 606105819);
                    b = ff(b, c, d, a, x[i+3], 22, -1044525330);
                    a = ff(a, b, c, d, x[i+4], 7, -176418897);
                    d = ff(d, a, b, c, x[i+5], 12, 1200080426);
                    c = ff(c, d, a, b, x[i+6], 17, -1473231341);
                    b = ff(b, c, d, a, x[i+7], 22, -45705983);
                    a = ff(a, b, c, d, x[i+8], 7, 1770035416);
                    d = ff(d, a, b, c, x[i+9], 12, -1958414417);
                    c = ff(c, d, a, b, x[i+10], 17, -42063);
                    b = ff(b, c, d, a, x[i+11], 22, -1990404162);
                    a = ff(a, b, c, d, x[i+12], 7, 1804603682);
                    d = ff(d, a, b, c, x[i+13], 12, -40341101);
                    c = ff(c, d, a, b, x[i+14], 17, -1502002290);
                    b = ff(b, c, d, a, x[i+15], 22, 1236535329);
                    
                    a = gg(a, b, c, d, x[i+1], 5, -165796510);
                    d = gg(d, a, b, c, x[i+6], 9, -1069501632);
                    c = gg(c, d, a, b, x[i+11], 14, 643717713);
                    b = gg(b, c, d, a, x[i+0], 20, -373897302);
                    a = gg(a, b, c, d, x[i+5], 5, -701558691);
                    d = gg(d, a, b, c, x[i+10], 9, 38016083);
                    c = gg(c, d, a, b, x[i+15], 14, -660478335);
                    b = gg(b, c, d, a, x[i+4], 20, -405537848);
                    a = gg(a, b, c, d, x[i+9], 5, 568446438);
                    d = gg(d, a, b, c, x[i+14], 9, -1019803690);
                    c = gg(c, d, a, b, x[i+3], 14, -187363961);
                    b = gg(b, c, d, a, x[i+8], 20, 1163531501);
                    a = gg(a, b, c, d, x[i+13], 5, -1444681467);
                    d = gg(d, a, b, c, x[i+2], 9, -51403784);
                    c = gg(c, d, a, b, x[i+7], 14, 1735328473);
                    b = gg(b, c, d, a, x[i+12], 20, -1926607734);
                    
                    a = hh(a, b, c, d, x[i+5], 4, -378558);
                    d = hh(d, a, b, c, x[i+8], 11, -2022574463);
                    c = hh(c, d, a, b, x[i+11], 16, 1839030562);
                    b = hh(b, c, d, a, x[i+14], 23, -35309556);
                    a = hh(a, b, c, d, x[i+1], 4, -1530992060);
                    d = hh(d, a, b, c, x[i+4], 11, 1272893353);
                    c = hh(c, d, a, b, x[i+7], 16, -155497632);
                    b = hh(b, c, d, a, x[i+10], 23, -1094730640);
                    a = hh(a, b, c, d, x[i+13], 4, 681279174);
                    d = hh(d, a, b, c, x[i+0], 11, -358537222);
                    c = hh(c, d, a, b, x[i+3], 16, -722521979);
                    b = hh(b, c, d, a, x[i+6], 23, 76029189);
                    a = hh(a, b, c, d, x[i+9], 4, -640364487);
                    d = hh(d, a, b, c, x[i+12], 11, -421815835);
                    c = hh(c, d, a, b, x[i+15], 16, 530742520);
                    b = hh(b, c, d, a, x[i+2], 23, -995338651);
                    
                    a = ii(a, b, c, d, x[i+0], 6, -198630844);
                    d = ii(d, a, b, c, x[i+7], 10, 1126891415);
                    c = ii(c, d, a, b, x[i+14], 15, -1416354905);
                    b = ii(b, c, d, a, x[i+5], 21, -57434055);
                    a = ii(a, b, c, d, x[i+12], 6, 1700485571);
                    d = ii(d, a, b, c, x[i+3], 10, -1894986606);
                    c = ii(c, d, a, b, x[i+10], 15, -1051523);
                    b = ii(b, c, d, a, x[i+1], 21, -2054922799);
                    a = ii(a, b, c, d, x[i+8], 6, 1873313359);
                    d = ii(d, a, b, c, x[i+15], 10, -30611744);
                    c = ii(c, d, a, b, x[i+6], 15, -1560198380);
                    b = ii(b, c, d, a, x[i+13], 21, 1309151649);
                    a = ii(a, b, c, d, x[i+4], 6, -145523070);
                    d = ii(d, a, b, c, x[i+11], 10, -1120210379);
                    c = ii(c, d, a, b, x[i+2], 15, 718787259);
                    b = ii(b, c, d, a, x[i+9], 21, -343485551);
                    
                    a = ad(a, olda);
                    b = ad(b, oldb);
                    c = ad(c, oldc);
                    d = ad(d, oldd);
                }
                return rh(a) + rh(b) + rh(c) + rh(d);
            }
        });
    </script>
</body>
</html>
