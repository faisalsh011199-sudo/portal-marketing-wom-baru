<!DOCTYPE html>
<html lang="id">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>WOM Finance - Portal Marketing</title>
<style>
*{box-sizing:border-box} body{font-family:Arial,sans-serif;margin:0;background:#f3f4f6}
header{background:#2563eb;color:white;padding:14px 16px;display:flex;justify-content:space-between;align-items:center}
header b{font-size:20px}
.btn-putih{background:white;color:#2563eb;border:none;padding:8px 14px;border-radius:6px;font-weight:bold}
.menu-btn{font-size:22px;background:none;border:none;color:white}
nav{background:white;display:none;padding:10px;text-align:center}
nav a{display:block;padding:12px;text-decoration:none;color:#333;border-bottom:1px solid #eee}
nav a.aktif{color:#2563eb;font-weight:bold;background:#eff6ff}
.sub{font-size:14px;color:#666}
.card{background:white;margin:14px;padding:16px;border-radius:12px}
label{display:block;margin-top:12px;font-weight:bold;font-size:14px}
input,textarea{width:100%;padding:12px;margin-top:6px;border:1px solid #ddd;border-radius:8px}
.btn{width:100%;padding:12px;border:none;border-radius:8px;margin-top:10px;font-weight:bold;cursor:pointer}
.btn-blue{background:#2563eb;color:white} .btn-grey{background:#e5e7eb;color:black;display:block;text-align:center}
#previewFoto{display:none;width:100%;margin-top:10px;border-radius:8px}
.halaman{display:none} .halaman.aktif{display:block}
.kotak{background:#eff6ff;padding:14px;border-radius:10px;margin-top:10px}
</style>
</head>
<body>
<header><div><button class="menu-btn" onclick="toggleMenu()">☰</button> <b>WOM Finance</b><br><span style="margin-left:32px;font-size:13px">Portal Marketing</span></div><div>FAISAL | <button class="btn-putih">Logout</button></div></header>
<nav id="menu">
<a href="#" onclick="buka('dashboard',this)" class="aktif">Dashboard</a>
<a href="#" onclick="buka('issue',this)">Pelaporan Issue</a>
<a href="#" onclick="buka('agency',this)">Agency</a>
<a href="#" onclick="buka('maintain',this)" class="sub">Maintain</a>
<a href="#" onclick="buka('rekrut',this)" class="sub">Rekrut MA</a>
<a href="#" onclick="buka('database',this)" class="sub">Input Database</a>
<a href="#" onclick="buka('biro',this)">Cek Biro Kredit</a>
<a href="#" onclick="buka('panduan',this)">Panduan</a>
<a href="#" onclick="buka('setting',this)">Setting</a>
</nav>
<div id="dashboard" class="halaman aktif"><div class="card"><h2>Dashboard</h2><div class="kotak">Selamat datang, FAISAL</div></div></div>
<div id="maintain" class="halaman"><div class="card">
<h2>Form Maintain</h2>
<label>No PK *</label><input id="noPK" placeholder="No PK">
<label>Nama Konsumen *</label><input id="nama" placeholder="Nama Konsumen">
<label>No HP *</label><input id="noHP" placeholder="No HP" type="tel">
<label>Tipe Kendaraan *</label><input id="tipe" placeholder="Tipe Kendaraan">
<label>Tahun *</label><input id="tahun" placeholder="Tahun" type="number">
<label>Keterangan *</label><textarea id="keterangan" placeholder="Keterangan"></textarea>
<label>Ambil Foto Maintain *</label>
<button class="btn btn-blue" type="button" onclick="document.getElementById('fotoKamera').click()">Ambil Foto</button>
<input type="file" id="fotoKamera" accept="image/*" capture="environment" hidden>
<label class="btn btn-grey">Upload dari Galeri<input type="file" id="fotoGaleri" accept="image/*" hidden></label>
<img id="previewFoto">
<button class="btn btn-blue" onclick="kirim()">Submit</button>
</div></div>
<div id="issue" class="halaman"><div class="card"><h2>Pelaporan Issue</h2><p>Form issue</p></div></div>
<div id="agency" class="halaman"><div class="card"><h2>Agency</h2><p>Pilih Maintain / Rekrut MA / Input Database</p></div></div>
<div id="rekrut" class="halaman"><div class="card"><h2>Rekrut MA</h2><label>Nama Calon MA</label><input placeholder="Nama"><button class="btn btn-blue">Submit</button></div></div>
<div id="database" class="halaman"><div class="card"><h2>Input Database</h2><label>Nama</label><input placeholder="Nama"><button class="btn btn-blue">Submit</button></div></div>
<div id="biro" class="halaman"><div class="card"><h2>Cek Biro Kredit</h2><label>NIK / Nama</label><input placeholder="NIK"><button class="btn btn-blue">Cek</button></div></div>
<div id="panduan" class="halaman"><div class="card"><h2>Panduan</h2><p>1. Buka Maintain<br>2. Isi form<br>3. Ambil Foto / Upload dari Galeri<br>4. Submit</p></div></div>
<div id="setting" class="halaman"><div class="card"><h2>Setting</h2><label>Nama</label><input value="FAISAL"><button class="btn btn-blue">Simpan</button></div></div>
<script>
function toggleMenu(){const m=document.getElementById('menu');m.style.display=m.style.display==='block'?'none':'block';}
function buka(id,el){document.querySelectorAll('.halaman').forEach(e=>e.classList.remove('aktif'));document.getElementById(id).classList.add('aktif');document.querySelectorAll('nav a').forEach(e=>e.classList.remove('aktif'));if(el)el.classList.add('aktif');toggleMenu();}
let fotoFile=null;
function preview(file){fotoFile=file;const p=document.getElementById('previewFoto');p.src=URL.createObjectURL(file);p.style.display='block';}
document.getElementById('fotoKamera').addEventListener('change',e=>{if(e.target.files[0])preview(e.target.files[0])});
document.getElementById('fotoGaleri').addEventListener('change',e=>{if(e.target.files[0])preview(e.target.files[0])});
function kirim(){const n=document.getElementById('nama').value,p=document.getElementById('noPK').value;if(!p||!n||!fotoFile){alert('Lengkapi No PK, Nama, dan Foto');return;}alert('Berhasil! Data '+n+' tersimpan.');buka('dashboard');}
</script>
</body>
</html>
