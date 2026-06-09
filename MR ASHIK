// ১. বটের জন্য একটি ভাসমান UI বা বক্স তৈরি করা
var botContainer = document.createElement('div');
botContainer.style.position = 'fixed';
botContainer.style.top = '20px';
botContainer.style.right = '20px';
botContainer.style.width = '250px';
botContainer.style.backgroundColor = '#1e1e2f';
botContainer.style.color = '#ffffff';
botContainer.style.border = '2px solid #7000ff';
botContainer.style.borderRadius = '10px';
botContainer.style.padding = '15px';
botContainer.style.zIndex = '999999';
botContainer.style.fontFamily = 'Arial, sans-serif';
botContainer.style.boxShadow = '0px 0px 15px rgba(0,0,0,0.5)';

// ২. বটের ভেতরের লেখা ও বাটন যোগ করা
botContainer.innerHTML = `
    <h3 style="margin: 0 0 10px 0; text-align: center; color: #00ffcc;">MY TRADING BOT</h3>
    <p id="bot-status" style="font-size: 13px; text-align: center;">System: Online & Ready</p>
    <button id="scan-btn" style="width: 100%; padding: 8px; background: #7000ff; color: white; border: none; border-radius: 5px; cursor: pointer; font-weight: bold;">SCAN CHART</button>
    <div id="result-box" style="margin-top: 10px; padding: 5px; text-align: center; font-weight: bold; display: none;"></div>
`;

document.body.appendChild(botContainer);

// ৩. বাটনে ক্লিক করলে কি হবে (স্ক্যানিং অ্যানিমেশন ও সিগন্যাল)
document.getElementById('scan-btn').addEventListener('click', function() {
    var statusText = document.getElementById('bot-status');
    var resultBox = document.getElementById('result-box');
    
    statusText.innerText = "SCANNING CHART DATA...";
    resultBox.style.display = "none";
    
    // ২ সেকেন্ড পর ফেক সিগন্যাল দেখাবে (যেমন ভিডিওতে দেখায়)
    setTimeout(function() {
        statusText.innerText = "Scan Complete!";
        resultBox.style.display = "block";
        
        // র্যান্ডম সিগন্যাল (CALL অথবা PUT)
        var signals = ["PUT 👇 (57%)", "CALL 👆 (62%)"];
        var randomSignal = signals[Math.floor(Math.random() * signals.length)];
        
        resultBox.innerText = randomSignal;
        if(randomSignal.includes("CALL")) {
            resultBox.style.color = "#00ff66";
        } else {
            resultBox.style.color = "#ff3333";
        }
    }, 2000);
});
