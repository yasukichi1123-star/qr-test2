# qr-test2
<!DOCTYPE html>
<html lang="ja">
<head>
<meta charset="UTF-8">
<title>QRコード動作確認</title>
<script src="https://unpkg.com/html5-qrcode"></script>
</head>
<body>

<h2>QRコードリーダー 動作確認</h2>
<button onclick="startScan()">カメラ起動</button>
<div id="reader" style="width:300px;margin:auto;"></div>

<script>
function startScan() {
  const qr = new Html5Qrcode("reader");
  qr.start(
    { facingMode: "environment" },
    { fps: 10, qrbox: 250 },
    text => {
      alert("読み取り成功：" + text);
      qr.stop();
    }
  ).catch(e => alert("起動失敗：" + e));
}
</script>

</body>
</html>
