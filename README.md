<!DOCTYPE html>
<html lang="id">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Zakiyyan | GOD LEVEL Portfolio</title>

  <link href="https://fonts.googleapis.com/css2?family=Orbitron:wght@400;700&family=Poppins:wght@300;400;600&display=swap" rel="stylesheet">

  <style>
    *{margin:0;padding:0;box-sizing:border-box}

    body{
      font-family:'Poppins',sans-serif;
      background:#020617;
      color:#fff;
      overflow-x:hidden;
    }

    canvas{position:fixed;top:0;left:0;z-index:0}

    .nav{
      position:fixed;top:0;width:100%;
      display:flex;justify-content:space-between;
      padding:20px 40px;z-index:3;
      background:rgba(0,0,0,0.4);
      backdrop-filter:blur(12px);
    }

    .nav h2{
      font-family:'Orbitron';
      background:linear-gradient(90deg,#38bdf8,#6366f1);
      -webkit-background-clip:text;
      -webkit-text-fill-color:transparent;
    }

    .nav a{color:#fff;margin-left:20px;text-decoration:none;font-size:14px;opacity:.7}
    .nav a:hover{opacity:1}

    .container{position:relative;z-index:2;padding:120px 40px;max-width:1100px;margin:auto}

    .hero{text-align:center;margin-bottom:60px}

    .hero h1{font-family:'Orbitron';font-size:48px}

    .typing{color:#38bdf8;margin-top:10px;height:20px}

    .card{
      background:rgba(255,255,255,0.05);
      border:1px solid rgba(255,255,255,0.1);
      backdrop-filter:blur(15px);
      border-radius:20px;
      padding:25px;
      margin-bottom:30px;
      position:relative;
      overflow:hidden;
      transition:.4s;
    }

    .card:hover{transform:translateY(-8px);box-shadow:0 0 40px rgba(56,189,248,.4)}

    .grid{display:grid;grid-template-columns:repeat(auto-fit,minmax(250px,1fr));gap:20px}

    .section-title{font-family:'Orbitron';margin-bottom:15px;opacity:.8}

    .info p{margin:6px 0;display:flex;justify-content:space-between;border-bottom:1px dashed rgba(255,255,255,0.1)}

    .btn{
      display:inline-block;margin-top:10px;padding:8px 18px;border-radius:20px;
      background:linear-gradient(90deg,#38bdf8,#6366f1);
      color:#fff;text-decoration:none;font-size:13px;
    }

    footer{text-align:center;margin-top:40px;opacity:.5;font-size:12px}

  </style>
</head>
<body>

<canvas id="bg"></canvas>

<div class="nav">
  <h2>ZAKI</h2>
  <div>
    <a href="#">Home</a>
    <a href="#about">About</a>
    <a href="#project">Project</a>
    <a href="#contact">Contact</a>
  </div>
</div>

<div class="container">

  <div class="hero">
    <h1>Zakiyyan</h1>
    <div class="typing" id="typing"></div>
  </div>

  <div id="about" class="card">
    <div class="section-title">Biodata</div>
    <div class="info">
      <p><span>Nama</span><span>Zakiyyan Akbar</span></p>
      <p><span>Tempat, Tgl Lahir</span><span>Malang, 21 Desember 2007</span></p>
      <p><span>Umur</span><span>18 Tahun</span></p>
      <p><span>Status</span><span>Pelajar</span></p>
      <p><span>Gender</span><span>Laki-laki</span></p>
      <p><span>Agama</span><span>Islam</span></p>
      <p><span>Alamat</span><span>DS. Kedungsalam, RT40/RW08 Kec. Donomulyo</span></p>
      <p><span>Email</span><span>zakkiakbar66@gmail.com</span></p>
      <p><span>Instagram</span><span>@zkyynakbr_</span></p>
      <p><span>TikTok</span><span>@jakiiiii21_</span></p>
    </div>
  </div>

  <div id="cv" class="card">
    <div class="section-title">CV Lengkap</div>
    <div class="info">
      <p><span>Pendidikan</span><span>SMK Islam Donomulyo - Teknik Komputer dan Jaringan</span></p>
      <p><span>Riwayat Organisasi</span><span></span></p>
      <p><span>•</span><span>Ketua PR IPNU Kedungsalam</span></p>
      <p><span>•</span><span>Pengurus Harian PR IPNU Kedungsalam</span></p>
      <p><span>•</span><span>Anggota Pagar Nusa Donomulyo</span></p>
      <p><span>•</span><span>Ketua Badan Eksekutif Siswa SMK Islam Donomulyo</span></p>
      <p><span>•</span><span>Dewan Kerja Ranting Donomulyo</span></p>
      <p><span>•</span><span>Dewan Ambalan Pangkalan SMK Islam Donomulyo</span></p>
      
    </div>
  </div>

  <div id="contact" class="card">
    <div class="section-title">Contact</div>
    <p>Email: zakkiakbar66@gmail.com</p>
    <p>WhatsApp: masih rahasia ya teman-teman atau bisa langsung ke ig</p>
  </div>

  <footer>© 2026 Zakiyyan — Gabut Saja </footer>

</div>

<script>
const text=["Data Diri Lengkap Saya"];
let i=0,j=0,cur="",del=false;
const el=document.getElementById("typing");
function loop(){
 cur=text[i];
 if(del){el.innerText=cur.substring(0,j--);if(j<0){del=false;i=(i+1)%text.length}}
 else{el.innerText=cur.substring(0,j++);if(j>cur.length){del=true}}
 setTimeout(loop,del?50:100);
}
loop();

const c=document.getElementById('bg');
const ctx=c.getContext('2d');
c.width=window.innerWidth;
c.height=window.innerHeight;
let p=[];
for(let i=0;i<80;i++){p.push({x:Math.random()*c.width,y:Math.random()*c.height,r:Math.random()*2,d:Math.random()})}
function draw(){
 ctx.clearRect(0,0,c.width,c.height);
 ctx.fillStyle='rgba(56,189,248,.7)';
 p.forEach(a=>{ctx.beginPath();ctx.arc(a.x,a.y,a.r,0,Math.PI*2);ctx.fill();a.y+=a.d;if(a.y>c.height){a.y=0;a.x=Math.random()*c.width}})
}
setInterval(draw,30);
</script>

</body>
</html>
