<!DOCTYPE html>
<html lang="id">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>SIMPEL-9 | SMAN 9 Mataram</title>
    
    <!-- 1. LIBRARY PENTING (CDN) -->
    <script crossorigin src="https://unpkg.com/react@18/umd/react.production.min.js"></script>
    <script crossorigin src="https://unpkg.com/react-dom@18/umd/react-dom.production.min.js"></script>
    <script src="https://unpkg.com/@babel/standalone/babel.min.js"></script>
    <script src="https://cdn.tailwindcss.com"></script>
    <script src="https://cdnjs.cloudflare.com/ajax/libs/html2pdf.js/0.10.1/html2pdf.bundle.min.js"></script>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;600;700&display=swap" rel="stylesheet">
    <link href="https://fonts.googleapis.com/css2?family=Tinos:wght@400;700&display=swap" rel="stylesheet">

    <style>
        /* GLOBAL STYLES */
        body { 
            font-family: 'Inter', sans-serif; 
            background-color: #f0f9ff; 
        }

        /* BACKGROUND POLA LOGIN (Opsional jika login aktif) */
        .login-pattern {
            background-color: #f8fafc;
            background-image: url("data:image/svg+xml,%3Csvg width='120' height='120' viewBox='0 0 120 120' xmlns='http://www.w3.org/2000/svg'%3E%3Cstyle%3E.s%7Bfill:none;stroke:%2394a3b8;stroke-width:1.5;stroke-linecap:round;stroke-linejoin:round;opacity:0.25;%7D%3C/style%3E%3Cpath class='s' d='M20 20 L40 40 M35 15 L45 25' /%3E%3Crect class='s' x='70' y='15' width='30' height='20' rx='2' /%3E%3Cpath class='s' d='M85 35 v5 m-10 0 h20' /%3E%3Cpath class='s' d='M30 90 L45 60 M25 90 q5 10 10 0 t 10 -5' /%3E%3Crect class='s' x='80' y='70' width='12' height='20' rx='6' /%3E%3Cpath class='s' d='M86 70 v6' /%3E%3C/svg%3E");
        }

        /* SCROLLBAR */
        ::-webkit-scrollbar { width: 8px; height: 8px; }
        ::-webkit-scrollbar-track { background: #f1f5f9; }
        ::-webkit-scrollbar-thumb { background: #94a3b8; border-radius: 4px; }
        ::-webkit-scrollbar-thumb:hover { background: #64748b; }

        /* TOMBOL 3D STYLE */
        .btn-3d { transition: all 0.1s; border-bottom-width: 4px; }
        .btn-3d:active { transform: translateY(2px); border-bottom-width: 0px; margin-top: 2px; box-shadow: inset 0 2px 4px 0 rgba(0, 0, 0, 0.1); }

        /* --- PENGATURAN CETAK KHUSUS (PRINT STYLE) --- */
        @media print {
            @page {
                size: A4 portrait;
                margin: 0; 
            }
            
            html, body {
                width: 210mm;
                height: auto;
                margin: 0;
                padding: 0;
                background-color: white;
                -webkit-print-color-adjust: exact; 
                font-family: 'Times New Roman', Times, serif !important;
            }

            /* Sembunyikan elemen UI saat mencetak */
            .no-print, aside, nav, header, button, input, select { 
                display: none !important; 
            }

            /* Kontainer Kertas */
            #printable-area { 
                display: block !important;
                width: 100% !important; 
                margin: 0 !important;
                /* Padding = Margin Kertas. Aman untuk Epson L120 */
                padding: 1.5cm 2cm 2cm 2cm !important; 
                box-shadow: none !important;
                border: none !important;
                position: relative !important;
                left: 0 !important;
                top: 0 !important;
                overflow: visible !important;
            }

            /* Typography Print */
            #printable-area * { font-size: 12pt !important; line-height: 1.3; }
            #printable-area h1 { font-size: 16pt !important; line-height: 1.2; }
            #printable-area h2 { font-size: 14pt !important; line-height: 1.2; }
            #printable-area h3 { font-size: 13pt !important; text-decoration: underline; }
            #printable-area .small-text { font-size: 10pt !important; }
            
            /* Tabel Print */
            table { width: 100% !important; border-collapse: collapse; margin-bottom: 10px !important; }
            th, td { padding: 4px 6px !important; border: 1px solid black !important; }
            tr { page-break-inside: avoid; }
            
            .signature-section { page-break-inside: avoid; break-inside: avoid; margin-top: 20px !important; }
            .print-footer { display: flex !important; }
        }
    </style>
</head>
<body>
    <div id="root"></div>

    <script type="text/babel">
        const { useState, useEffect, useMemo, useRef } = React;

        // --- DATA REFERENSI BARANG ---
        const REFERENCE_DB_RAW = [
            "Kertas HVS F4 70gsm", "Kertas HVS F4 80gsm", "Kertas HVS A4 70gsm", "Kertas HVS A4 80gsm", "Kertas HVS A3 80gsm",
            "Kertas Folio bergaris", "Kertas Buram", "Kertas Sampul coklat", "Kertas Asturo", "Kertas Manila",
            "Kertas Karton", "Kertas Buffalo", "Kertas Origami", "Kertas Stiker A4", "Kertas Label",
            "Amplop putih kecil", "Amplop putih besar", "Amplop coklat kecil", "Amplop coklat besar",
            "Map snelhecter", "Map ordner besar", "Map ordner kecil", "Map plastik tali", "Map folder gantung", "Map plastik L",
            "Binder klip kecil", "Binder klip sedang", "Binder klip besar", "Staples kecil", "Staples besar",
            "Isi staples kecil", "Isi staples besar", "Lakban bening", "Lakban coklat", "Double tape", "Solasi kecil",
            "Cutter", "Isi cutter", "Penggaris 30 cm", "Penggaris besi", "Tipe-x cair", "Tipe-x tape",
            "Ballpoint hitam", "Ballpoint biru", "Ballpoint merah", "Spidol papan tulis hitam", "Spidol papan tulis biru",
            "Spidol permanen hitam", "Spidol permanen biru", "Pensil 2B", "Pensil HB", "Rautan pensil", "Penghapus pensil",
            "Highlighter stabilo", "Sticky note kecil", "Sticky note besar", "Buku Agenda", "Buku Ekspedisi", "Buku Kas",
            "Buku Absensi", "Buku Inventaris", "Buku Tulis 38 lembar", "Buku Tulis 58 lembar", "Buku Gambar A3", "Buku Gambar A4",
            "Kertas Plano", "Kertas Poster", "Kertas Foto Glossy", "Kertas Foto Matte",
            "Flashdisk 16GB", "Flashdisk 32GB", "Flashdisk 64GB", "Mouse wireless", "Mouse kabel", "Keyboard",
            "Kabel data", "Kabel HDMI", "Kabel LAN", "Toner printer HP", "Toner printer Canon", "Tinta printer Epson hitam",
            "Tinta printer Epson warna", "Drum cartridge", "Kertas thermal printer", "CD/DVD kosong",
            "Kabel rol", "Stop kontak", "Terminal listrik", "Bohlam LED", "Baterai AA", "Baterai AAA",
            "Dispenser air", "Air galon", "Gelas plastik", "Tisu muka", "Tisu gulung", "Sabun cuci tangan", "Sabun cair pel",
            "Sapu lidi", "Sapu ijuk", "Sapu lantai", "Sikat lantai", "Kain pel", "Ember", "Serokan air", "Karbol", "Disinfektan",
            "Tempat sampah kecil", "Tempat sampah besar", "Kantong sampah hitam", "Masker medis", "Tisu basah", "Handsanitizer",
            "Sarung tangan plastik", "Obeng +", "Obeng –", "Palu", "Tang", "Lem kertas", "Lem fox", "Lem lilin", "Lem tembak",
            "Refill lem tembak", "Lakban kertas", "Papan pengumuman", "Kapur tulis putih", "Kapur tulis warna", "Penghapus papan tulis",
            "Stopwatch", "Meteran", "Bendera merah putih kecil", "Bendera merah putih besar", "Peluit", "Rompi kegiatan",
            "Plastik laminating A4", "Plastik laminating F4", "Mesin laminating", "Mesin fotokopi toner",
            "Kertas karbon", "Stempel", "Bantalan stempel", "Tinta stempel", "Buku tamu", "Kardus arsip", "Box file",
            "Tali rafia", "Benang kasur", "Lem kayu", "Kanvas kain", "Sarung kursi"
        ];

        // --- DATABASE REFERENSI UNIT KERJA ---
        const REFERENCE_UNITS_RAW = [
            "Kepala Sekolah", "Wakasek Kurikulum", "Staf Kurikulum", "Koordinator Mapel", "Guru Mapel", "Wali Kelas", "Guru BK",
            "Wakasek Kesiswaan", "Pembina OSIS", "Pembina Ekstrakurikuler", "Tim Tata Tertib", "UKS",
            "Wakasek Sarpras", "Staf Sarpras", "Logistik / Persediaan", "Petugas Lab", "Pustakawan", "Teknisi IT", "Kebersihan", "Keamanan",
            "Wakasek Humas", "Staf Humas", "Media Sosial", "Kemitraan",
            "Tata Usaha", "Staf TU", "Bendahara", "Dapodik", "Kepegawaian", "Komite Sekolah"
        ];

        // --- HELPER: DETEKSI SATUAN OTOMATIS ---
        const detectUnit = (name) => {
            const n = name.toLowerCase();
            if (n.includes('kertas') && !n.includes('lakban') && !n.includes('thermal')) return 'Rim';
            if (n.includes('buku') || n.includes('agenda') || n.includes('ekspedisi') || n.includes('kas')) return 'Buku';
            if (n.includes('map')) return 'Buah';
            if (n.includes('lakban') || n.includes('solasi') || n.includes('double tape') || n.includes('kabel rol')) return 'Rol';
            if (n.includes('tinta') || n.includes('lem') || n.includes('karbol') || n.includes('sabun cair') || n.includes('hand sanitizer')) return 'Botol';
            if (n.includes('pen') || n.includes('pensil') || n.includes('spidol') || n.includes('penggaris') || n.includes('cutter')) return 'Batang';
            if (n.includes('amplop') || n.includes('staples') || n.includes('clip') || n.includes('tisu')) return 'Kotak';
            if (n.includes('mouse') || n.includes('keyboard') || n.includes('flashdisk') || n.includes('toner') || n.includes('cartridge') || n.includes('stopwatch') || n.includes('mesin') || n.includes('sapu') || n.includes('pel') || n.includes('ember') || n.includes('tempat sampah')) return 'Unit';
            return 'Pcs'; // Default
        };

        // --- 1. LOGO BARU SIMPEL-9 (SVG Vektor) ---
        const SimpelLogo = ({ size = 60, className }) => (
            <svg width={size} height={size} viewBox="0 0 100 100" fill="none" xmlns="http://www.w3.org/2000/svg" className={className}>
                <defs>
                    <linearGradient id="boxGrad" x1="20" y1="20" x2="80" y2="80" gradientUnits="userSpaceOnUse">
                        <stop offset="0%" stopColor="#3B82F6" />
                        <stop offset="100%" stopColor="#1E3A8A" />
                    </linearGradient>
                </defs>
                {/* Box Logistik 3D */}
                <path d="M50 85L20 68V32L50 15L80 32V68L50 85Z" fill="url(#boxGrad)" stroke="white" strokeWidth="3" strokeLinejoin="round"/>
                <path d="M20 32L50 48L80 32" stroke="white" strokeWidth="3" strokeLinecap="round" strokeLinejoin="round"/>
                <path d="M50 48V85" stroke="white" strokeWidth="3" strokeLinecap="round" strokeLinejoin="round"/>
                
                {/* Inisial 'S' / '9' yang menyatu dengan box */}
                <path d="M65 45 C 65 45, 70 40, 60 35 C 50 30, 40 40, 50 50 C 60 60, 50 70, 40 65" stroke="#FBBF24" strokeWidth="5" strokeLinecap="round" fill="none"/>
                <circle cx="70" cy="70" r="12" fill="#FBBF24" stroke="white" strokeWidth="2"/>
                <text x="70" y="76" fontSize="16" fontWeight="900" fill="#1E3A8A" textAnchor="middle" fontFamily="Arial">9</text>
            </svg>
        );

        // --- KOMPONEN IKON ---
        const Icon = ({ name, size = 20, className }) => {
            const icons = {
                home: <svg xmlns="http://www.w3.org/2000/svg" width={size} height={size} viewBox="0 0 24 24" fill="none" stroke="currentColor" strokeWidth="2" strokeLinecap="round" strokeLinejoin="round" className={className}><path d="M3 9l9-7 9 7v11a2 2 0 0 1-2 2H5a2 2 0 0 1-2-2z"></path><polyline points="9 22 9 12 15 12 15 22"></polyline></svg>,
                in: <svg xmlns="http://www.w3.org/2000/svg" width={size} height={size} viewBox="0 0 24 24" fill="none" stroke="currentColor" strokeWidth="2" strokeLinecap="round" strokeLinejoin="round" className={className}><path d="M12 5v14M5 12h14"/></svg>,
                out: <svg xmlns="http://www.w3.org/2000/svg" width={size} height={size} viewBox="0 0 24 24" fill="none" stroke="currentColor" strokeWidth="2" strokeLinecap="round" strokeLinejoin="round" className={className}><path d="M5 12h14"/></svg>,
                settings: <svg xmlns="http://www.w3.org/2000/svg" width={size} height={size} viewBox="0 0 24 24" fill="none" stroke="currentColor" strokeWidth="2" strokeLinecap="round" strokeLinejoin="round" className={className}><path d="M12.22 2h-.44a2 2 0 0 0-2 2v.18a2 2 0 0 1-1 1.73l-.43.25a2 2 0 0 1-2 0l-.15-.08a2 2 0 0 0-2.73.73l-.22.38a2 2 0 0 0 .73 2.73l.15.1a2 2 0 0 1 1 1.72v.51a2 2 0 0 1-1 1.74l-.15.09a2 2 0 0 0-.73 2.73l.22.38a2 2 0 0 0 2.73.73l.15-.08a2 2 0 0 1 2 0l.43.25a2 2 0 0 1 1 1.73V20a2 2 0 0 0 2 2h.44a2 2 0 0 0 2-2v-.18a2 2 0 0 1 1-1.73l.43-.25a2 2 0 0 1 2 0l.15.08a2 2 0 0 0 2.73-.73l.22-.38a2 2 0 0 0-.73-2.73l-.15-.1a2 2 0 0 1-1-1.72v-.51a2 2 0 0 1 1-1.74l.15-.09a2 2 0 0 0 .73-2.73l-.22-.38a2 2 0 0 0-2.73-.73l-.15.08a2 2 0 0 1-2 0l-.43-.25a2 2 0 0 1-1-1.73V4a2 2 0 0 0-2-2z"></path><circle cx="12" cy="12" r="3"></circle></svg>,
                fileText: <svg xmlns="http://www.w3.org/2000/svg" width={size} height={size} viewBox="0 0 24 24" fill="none" stroke="currentColor" strokeWidth="2" strokeLinecap="round" strokeLinejoin="round" className={className}><path d="M14 2H6a2 2 0 0 0-2 2v16a2 2 0 0 0 2 2h12a2 2 0 0 0 2-2V8z"></path><polyline points="14 2 14 8 20 8"></polyline><line x1="16" y1="13" x2="8" y2="13"></line><line x1="16" y1="17" x2="8" y2="17"></line><polyline points="10 9 9 9 8 9"></polyline></svg>,
                trash: <svg xmlns="http://www.w3.org/2000/svg" width={size} height={size} viewBox="0 0 24 24" fill="none" stroke="currentColor" strokeWidth="2" strokeLinecap="round" strokeLinejoin="round" className={className}><polyline points="3 6 5 6 21 6"></polyline><path d="M19 6v14a2 2 0 0 1-2 2H7a2 2 0 0 1-2-2V6m3 0V4a2 2 0 0 1 2-2h4a2 2 0 0 1 2 2v2"></path></svg>,
                printer: <svg xmlns="http://www.w3.org/2000/svg" width={size} height={size} viewBox="0 0 24 24" fill="none" stroke="currentColor" strokeWidth="2" strokeLinecap="round" strokeLinejoin="round" className={className}><polyline points="6 9 6 2 18 2 18 9"></polyline><path d="M6 18H4a2 2 0 0 1-2-2v-5a2 2 0 0 1 2-2h16a2 2 0 0 1 2 2v5a2 2 0 0 1-2 2h-2"></path><rect x="6" y="14" width="12" height="8"></rect></svg>,
                download: <svg xmlns="http://www.w3.org/2000/svg" width={size} height={size} viewBox="0 0 24 24" fill="none" stroke="currentColor" strokeWidth="2" strokeLinecap="round" strokeLinejoin="round" className={className}><path d="M21 15v4a2 2 0 0 1-2 2H5a2 2 0 0 1-2-2v-4"></path><polyline points="7 10 12 15 17 10"></polyline><line x1="12" y1="15" x2="12" y2="3"></line></svg>,
                edit: <svg xmlns="http://www.w3.org/2000/svg" width={size} height={size} viewBox="0 0 24 24" fill="none" stroke="currentColor" strokeWidth="2" strokeLinecap="round" strokeLinejoin="round" className={className}><path d="M11 4H4a2 2 0 0 0-2 2v14a2 2 0 0 0 2 2h14a2 2 0 0 0 2-2v-7"></path><path d="M18.5 2.5a2.121 2.121 0 0 1 3 3L12 15l-4 1 1-4 9.5-9.5z"></path></svg>,
                alert: <svg xmlns="http://www.w3.org/2000/svg" width={size} height={size} viewBox="0 0 24 24" fill="none" stroke="currentColor" strokeWidth="2" strokeLinecap="round" strokeLinejoin="round" className={className}><circle cx="12" cy="12" r="10"></circle><line x1="12" y1="8" x2="12" y2="12"></line><line x1="12" y1="16" x2="12.01" y2="16"></line></svg>,
                trending: <svg xmlns="http://www.w3.org/2000/svg" width={size} height={size} viewBox="0 0 24 24" fill="none" stroke="currentColor" strokeWidth="2" strokeLinecap="round" strokeLinejoin="round" className={className}><polyline points="23 6 13.5 15.5 8.5 10.5 1 18"></polyline><polyline points="17 6 23 6 23 12"></polyline></svg>,
                arrowLeft: <svg xmlns="http://www.w3.org/2000/svg" width={size} height={size} viewBox="0 0 24 24" fill="none" stroke="currentColor" strokeWidth="2" strokeLinecap="round" strokeLinejoin="round" className={className}><line x1="19" y1="12" x2="5" y2="12"></line><polyline points="12 19 5 12 12 5"></polyline></svg>,
                camera: <svg xmlns="http://www.w3.org/2000/svg" width={size} height={size} viewBox="0 0 24 24" fill="none" stroke="currentColor" strokeWidth="2" strokeLinecap="round" strokeLinejoin="round" className={className}><path d="M23 19a2 2 0 0 1-2 2H3a2 2 0 0 1-2-2V8a2 2 0 0 1 2-2h4l2-3h6l2 3h4a2 2 0 0 1 2 2z"></path><circle cx="12" cy="13" r="4"></circle></svg>,
                menu: <svg xmlns="http://www.w3.org/2000/svg" width={size} height={size} viewBox="0 0 24 24" fill="none" stroke="currentColor" strokeWidth="2" strokeLinecap="round" strokeLinejoin="round" className={className}><line x1="3" y1="12" x2="21" y2="12"></line><line x1="3" y1="6" x2="21" y2="6"></line><line x1="3" y1="18" x2="21" y2="18"></line></svg>,
                x: <svg xmlns="http://www.w3.org/2000/svg" width={size} height={size} viewBox="0 0 24 24" fill="none" stroke="currentColor" strokeWidth="2" strokeLinecap="round" strokeLinejoin="round" className={className}><line x1="18" y1="6" x2="6" y2="18"></line><line x1="6" y1="6" x2="18" y2="18"></line></svg>,
                plus: <svg xmlns="http://www.w3.org/2000/svg" width={size} height={size} viewBox="0 0 24 24" fill="none" stroke="currentColor" strokeWidth="2" strokeLinecap="round" strokeLinejoin="round" className={className}><line x1="12" y1="5" x2="12" y2="19"></line><line x1="5" y1="12" x2="19" y2="12"></line></svg>,
                logout: <svg xmlns="http://www.w3.org/2000/svg" width={size} height={size} viewBox="0 0 24 24" fill="none" stroke="currentColor" strokeWidth="2" strokeLinecap="round" strokeLinejoin="round" className={className}><path d="M9 21H5a2 2 0 0 1-2-2V5a2 2 0 0 1 2-2h4"></path><polyline points="16 17 21 12 16 7"></polyline><line x1="21" y1="12" x2="9" y2="12"></line></svg>,
                cloud: <svg xmlns="http://www.w3.org/2000/svg" width={size} height={size} viewBox="0 0 24 24" fill="none" stroke="currentColor" strokeWidth="2" strokeLinecap="round" strokeLinejoin="round" className={className}><path d="M18 10h-1.26A8 8 0 1 0 9 20h9a5 5 0 0 0 0-10z"></path></svg>
            };
            return icons[name] || null;
        };

        // --- UI COMPONENTS ---
        const NavButton = ({ active, onClick, icon, label }) => (
            <button 
                onClick={onClick}
                className={`w-full flex items-center gap-3 px-4 py-3 rounded-lg transition-all duration-200 text-sm md:text-base btn-3d border-b-4 ${
                    active 
                    ? 'bg-yellow-400 border-yellow-600 text-slate-900 font-bold shadow-lg' 
                    : 'bg-slate-700 border-slate-900 text-slate-300 hover:bg-slate-600 hover:text-white shadow-md'
                }`}
            >
                <Icon name={icon} className={active ? 'text-slate-900' : 'text-slate-400'} />
                {label}
            </button>
        );

        const Input = ({ label, type = "text", ...props }) => (
            <div>
                <label className="block mb-1 text-sm font-medium text-slate-600">{label}</label>
                <input 
                    type={type} 
                    className="w-full border border-gray-300 rounded-lg p-2.5 focus:ring-4 focus:ring-blue-100 focus:border-blue-500 focus:outline-none transition-shadow bg-white text-slate-800 shadow-sm"
                    {...props}
                />
            </div>
        );

        const LoadingOverlay = ({ text }) => (
            <div className="fixed inset-0 bg-slate-900/70 z-50 flex flex-col items-center justify-center text-white backdrop-blur-sm">
                <div className="animate-spin rounded-full h-12 w-12 border-t-4 border-b-4 border-white mb-4"></div>
                <p className="font-bold text-lg animate-pulse">{text}</p>
            </div>
        );

        const StatCard = ({ title, value, icon, color, textColor }) => (
            <div className={`p-6 rounded-2xl border-b-4 border-r-4 border-slate-200 bg-white flex items-center justify-between transform hover:-translate-y-1 transition duration-200 ${color.replace('border-slate-200', '')}`}>
                <div><p className="text-xs text-slate-400 uppercase font-bold tracking-wider">{title}</p><p className={`text-3xl font-extrabold mt-1 ${textColor}`}>{value}</p></div>
                <div className={`p-4 rounded-xl bg-slate-50 shadow-inner ${textColor}`}><Icon name={icon} size={28} /></div>
            </div>
        );

        // --- PREVIEW MODE ---
        const PreviewMode = ({ data, config, onBack }) => {
            const [loading, setLoading] = useState(false);
            const isReport = Array.isArray(data);
            
            const handleDownloadPDF = () => {
                const element = document.getElementById('printable-area');
                if (!element || !window.html2pdf) { alert("Sistem PDF belum siap."); return; }
                setLoading(true);
                
                let filename = 'Dokumen.pdf';
                if (isReport) {
                    filename = `Laporan_Rekap_${new Date().toISOString().split('T')[0]}.pdf`;
                } else {
                    const safeId = (data.nomorBukti || data.id).toString().replace(/[^a-zA-Z0-9]/g, '_');
                    filename = `Bukti_${data.type === 'in' ? 'Masuk' : 'Keluar'}_${safeId}.pdf`;
                }

                const opt = {
                    margin: 0,
                    filename: filename,
                    image: { type: 'jpeg', quality: 0.98 },
                    html2canvas: { scale: 2, useCORS: true, width: 794 },
                    jsPDF: { unit: 'mm', format: 'a4', orientation: 'portrait' },
                    pagebreak: { mode: ['avoid-all', 'css', 'legacy'] }
                };
                window.html2pdf().set(opt).from(element).save().then(() => setLoading(false));
            };

            // Data preparation
            const itemsToDisplay = isReport ? data : (data.items && data.items.length > 0 ? data.items : [data]);
            const title = isReport ? `LAPORAN ${config.reportTitle || 'TRANSAKSI'}` : `BUKTI ${data.type === 'in' ? 'PENERIMAAN' : 'PENGAMBILAN'} BARANG`;
            const subTitle = isReport ? `Periode: ${new Date().toLocaleDateString('id-ID')}` : `Nomor: ${data.nomorBukti || `(Draft) #${data.id}`}`;
            
            // Helper function to format date
            const formatDate = (dateString) => {
                const date = new Date(dateString);
                return date.toLocaleDateString('id-ID', { day: 'numeric', month: 'long', year: 'numeric' });
            };

            return (
                <div className="space-y-6 animate-fade-in pb-10 w-full">
                    <div className="no-print bg-white p-4 rounded-xl shadow-lg border border-slate-200 flex flex-col md:flex-row justify-between items-center sticky top-0 z-20 gap-3">
                        <button onClick={onBack} className="flex items-center gap-2 text-slate-600 hover:text-slate-900 btn-3d bg-gray-100 border-gray-300 py-2 px-4 rounded-lg font-bold"><Icon name="arrowLeft" /> Kembali</button>
                        <div className="flex gap-3 w-full md:w-auto">
                            <button onClick={() => window.print()} className="flex-1 md:flex-none flex justify-center items-center gap-2 btn-3d bg-slate-100 border-slate-300 text-slate-700 px-6 py-2 rounded-lg font-bold"><Icon name="printer" /> Cetak</button>
                            <button onClick={handleDownloadPDF} disabled={loading} className={`flex-1 md:flex-none flex justify-center items-center gap-2 btn-3d bg-red-500 border-red-700 text-white px-6 py-2 rounded-lg font-bold ${loading ? 'opacity-50' : ''}`}>{loading ? 'Proses...' : <><Icon name="download" /> PDF</>}</button>
                        </div>
                    </div>
                    <div className="flex justify-center w-full overflow-x-auto">
                        <div id="printable-area" className="bg-white shadow-2xl text-black relative flex flex-col" 
                             style={{ 
                                 width: '210mm', 
                                 minHeight: '297mm', 
                                 padding: '1cm 1.5cm 1cm 1.5cm', 
                                 boxSizing: 'border-box',
                                 fontFamily: "'Times New Roman', Times, serif",
                                 fontSize: '12pt'
                             }}>
                            <div className="text-center border-b-4 border-double border-black pb-2 mb-4 relative">
                                {config.logo && <img src={config.logo} alt="Logo" className="absolute left-0 top-0 w-16 h-16 object-contain hidden md:block" />}
                                <h2 style={{fontSize: '14pt', fontWeight: 'bold', textTransform: 'uppercase', lineHeight: '1.2'}}>{config.pemda}</h2>
                                <h1 style={{fontSize: '16pt', fontWeight: 'bold', textTransform: 'uppercase', lineHeight: '1.2'}}>{config.sekolah}</h1>
                                <p style={{fontSize: '11pt', fontStyle: 'italic'}}>{config.alamat}</p>
                            </div>
                            <div className="text-center mb-6">
                                <h3 style={{fontSize: '14pt', fontWeight: 'bold', textDecoration: 'underline', textTransform: 'uppercase', marginBottom: '4px'}}>
                                    {title}
                                </h3>
                                <p style={{fontSize: '12pt', fontWeight: 'bold'}}>{subTitle}</p>
                            </div>
                            
                            {!isReport && (
                            <div className="mb-4 flex justify-between items-start">
                                <table style={{width: '100%', fontSize: '12pt'}}>
                                    <tbody>
                                        <tr><td style={{width: '160px', verticalAlign: 'top', padding: '2px 0'}}>Tanggal Transaksi</td><td style={{verticalAlign: 'top', padding: '2px 0'}}>: {formatDate(data.tanggal)}</td></tr>
                                        <tr><td style={{fontWeight: 'bold', verticalAlign: 'top', padding: '2px 0'}}>{data.type === 'in' ? 'Diterima Dari' : 'Unit Penerima'}</td><td style={{verticalAlign: 'top', padding: '2px 0'}}>: {data.type === 'in' ? data.rekanan : data.unitKerja}</td></tr>
                                    </tbody>
                                </table>
                            </div>
                            )}
                            
                            <table style={{width: '100%', borderCollapse: 'collapse', marginBottom: '20px', fontSize: '11pt'}}>
                                <thead>
                                    <tr style={{backgroundColor: '#f3f4f6'}}>
                                        <th style={{border: '1px solid black', padding: '4px', textAlign: 'center', width: '40px'}}>No</th>
                                        {isReport && <th style={{border: '1px solid black', padding: '4px', textAlign: 'left', width: '80px'}}>Tanggal</th>}
                                        {isReport && <th style={{border: '1px solid black', padding: '4px', textAlign: 'left', width: '100px'}}>No. Bukti</th>}
                                        <th style={{border: '1px solid black', padding: '4px', textAlign: 'left'}}>Uraian Barang</th>
                                        {isReport ? (
                                           <>
                                            <th style={{border: '1px solid black', padding: '4px', textAlign: 'center', width: '60px'}}>Masuk</th>
                                            <th style={{border: '1px solid black', padding: '4px', textAlign: 'center', width: '60px'}}>Keluar</th>
                                            <th style={{border: '1px solid black', padding: '4px', textAlign: 'center', width: '60px'}}>Satuan</th>
                                           </>
                                        ) : (
                                           <>
                                            <th style={{border: '1px solid black', padding: '4px', textAlign: 'center', width: '80px'}}>Satuan</th>
                                            <th style={{border: '1px solid black', padding: '4px', textAlign: 'center', width: '80px'}}>Jumlah</th>
                                           </>
                                        )}
                                        <th style={{border: '1px solid black', padding: '4px', textAlign: 'left'}}>Ket</th>
                                    </tr>
                                </thead>
                                <tbody>
                                {isReport ? (
                                    itemsToDisplay.map((tx, idx) => {
                                        const rowItems = tx.items && tx.items.length > 0 ? tx.items : [{namaBarang: tx.namaBarang, jumlah: tx.jumlah, satuan: tx.satuan, keterangan: tx.keterangan}];
                                        return rowItems.map((item, i) => (
                                            <tr key={`${idx}-${i}`}>
                                                <td style={{border: '1px solid black', padding: '4px', textAlign: 'center'}}>{i === 0 ? idx + 1 : ''}</td>
                                                <td style={{border: '1px solid black', padding: '4px', fontSize: '10pt'}}>{i === 0 ? formatDate(tx.tanggal) : ''}</td>
                                                <td style={{border: '1px solid black', padding: '4px', fontSize: '10pt'}}>{i === 0 ? (tx.nomorBukti ? tx.nomorBukti.split('/')[0] : '-') : ''}</td>
                                                <td style={{border: '1px solid black', padding: '4px', fontWeight: 'bold'}}>{item.namaBarang}</td>
                                                <td style={{border: '1px solid black', padding: '4px', textAlign: 'center'}}>{tx.type === 'in' ? item.jumlah : '-'}</td>
                                                <td style={{border: '1px solid black', padding: '4px', textAlign: 'center'}}>{tx.type === 'out' ? item.jumlah : '-'}</td>
                                                <td style={{border: '1px solid black', padding: '4px', textAlign: 'center'}}>{item.satuan}</td>
                                                <td style={{border: '1px solid black', padding: '4px', fontSize: '10pt'}}>{item.keterangan || (i===0 ? tx.keterangan : '-')}</td>
                                            </tr>
                                        ));
                                    })
                                ) : (
                                    itemsToDisplay.map((item, idx) => (
                                        <tr key={idx}>
                                            <td style={{border: '1px solid black', padding: '4px', textAlign: 'center'}}>{idx + 1}</td>
                                            <td style={{border: '1px solid black', padding: '4px', fontWeight: 'bold'}}>{item.namaBarang}</td>
                                            <td style={{border: '1px solid black', padding: '4px', textAlign: 'center'}}>{item.satuan}</td>
                                            <td style={{border: '1px solid black', padding: '4px', textAlign: 'center', fontWeight: 'bold'}}>{item.jumlah}</td>
                                            <td style={{border: '1px solid black', padding: '4px'}}>{item.keterangan}</td>
                                        </tr>
                                    ))
                                )}
                                </tbody>
                            </table>

                            {/* Area Tanda Tangan */}
                            <div className="flex justify-between mt-8 px-4 signature-section" style={{fontSize: '12pt'}}>
                                <div className="text-center w-5/12">
                                    {data.type === 'in' ? (
                                        <>
                                            <p style={{marginBottom: '4px'}}>Mengetahui,</p>
                                            <p style={{fontWeight: 'bold'}}>{config.jabatanAtasan || "Atasan Langsung"}</p>
                                            <div style={{height: '60px'}}></div>
                                            <p style={{fontWeight: 'bold', textDecoration: 'underline', whiteSpace: 'nowrap'}}>{config.atasan}</p>
                                            <p>NIP. {config.nipAtasan}</p>
                                        </>
                                    ) : (
                                        <>
                                            <p style={{marginBottom: '4px'}}>&nbsp;</p>
                                            <p style={{fontWeight: 'bold'}}>Unit Penerima</p>
                                            <div style={{height: '60px'}}></div>
                                            <p style={{fontWeight: 'bold', textDecoration: 'underline', whiteSpace: 'nowrap'}}>{data.unitKerja}</p>
                                            <p>(Unit Kerja)</p>
                                        </>
                                    )}
                                </div>
                                <div className="text-center w-5/12">
                                    <p style={{marginBottom: '4px'}}>Mataram, {isReport ? new Date().toLocaleDateString('id-ID', { day: 'numeric', month: 'long', year: 'numeric' }) : formatDate(data.tanggal)}</p>
                                    <p style={{fontWeight: 'bold'}}>
                                        {isReport ? "Penyimpan Barang" : (data.type === 'in' ? "Penyimpan Barang" : "Yang Menyerahkan")}
                                    </p>
                                    <div style={{height: '60px'}}></div>
                                    <p style={{fontWeight: 'bold', textDecoration: 'underline', whiteSpace: 'nowrap'}}>{config.penyimpan}</p>
                                    <p>NIP. {config.nipPenyimpan}</p>
                                </div>
                            </div>
                            <div className="mt-auto pt-4 flex justify-between items-end opacity-50 signature-section" style={{ marginTop: 'auto' }}>
                                <div style={{fontSize: '9pt', fontFamily: 'sans-serif', display: 'flex', alignItems: 'center'}}>Dokumen ini dicetak melalui aplikasi <b>SIMPEL-9</b><br/>SMAN 9 Mataram</div>
                                {config.logo && <img src={config.logo} alt="Logo App" style={{height: '30px', width: 'auto', filter: 'grayscale(100%)'}} class="print-footer" />}
                            </div>
                        </div>
                    </div>
                </div>
            );
        };

        // --- DASHBOARD ---
        const DashboardHome = ({ stats, recentTransactions, onNavigate, config }) => (
            <div className="space-y-6 animate-fade-in">
                <div className="bg-gradient-to-br from-blue-900 to-blue-600 rounded-2xl p-8 text-white shadow-xl border border-blue-800">
                    <h2 className="text-2xl md:text-3xl font-extrabold mb-2 tracking-tight">Selamat Datang di SIMPEL-9</h2>
                    <p className="opacity-90 text-sm md:text-base font-medium">Sistem Persediaan Logistik - {config.sekolah}</p>
                    <div className="mt-6 flex flex-col md:flex-row gap-4">
                        <button onClick={() => onNavigate('in')} className="btn-3d bg-white text-blue-900 border-blue-200 font-bold px-6 py-3 rounded-xl shadow-lg hover:bg-blue-50 flex items-center justify-center gap-2">
                            <Icon name="in" className="text-green-600"/> Input Penerimaan
                        </button>
                        <button onClick={() => onNavigate('out')} className="btn-3d bg-blue-800 border-blue-950 text-white font-bold px-6 py-3 rounded-xl shadow-lg hover:bg-blue-700 flex items-center justify-center gap-2">
                            <Icon name="out" className="text-red-400"/> Input Pengeluaran
                        </button>
                    </div>
                </div>
                <div className="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-4">
                    <StatCard title="Jenis Barang" value={stats.totalItems} icon="box" color="bg-white border-blue-100" textColor="text-slate-700" />
                    <StatCard title="Barang Masuk" value={stats.inTx} icon="in" color="bg-white border-blue-100" textColor="text-green-600" />
                    <StatCard title="Barang Keluar" value={stats.outTx} icon="out" color="bg-white border-blue-100" textColor="text-red-600" />
                    <StatCard title="Stok Menipis" value={stats.lowStock} icon="alert" color={stats.lowStock > 0 ? "bg-red-50 border-red-200" : "bg-white border-blue-100"} textColor={stats.lowStock > 0 ? "text-red-600" : "text-slate-400"} />
                </div>
                <div className="bg-white rounded-2xl shadow-lg border border-blue-100 overflow-hidden">
                    <div className="p-5 border-b border-blue-50 flex justify-between items-center bg-blue-50/50">
                        <h3 className="font-bold text-blue-900 flex items-center gap-2 text-lg"><Icon name="trending" size={20} /> Aktivitas Terbaru</h3>
                        <button onClick={() => onNavigate('report')} className="text-sm text-blue-500 hover:text-blue-800 font-semibold hover:underline">Lihat Semua &rarr;</button>
                    </div>
                    <div className="overflow-x-auto">
                        <table className="w-full text-sm text-left text-slate-600">
                            <thead className="text-xs text-blue-500 uppercase bg-white border-b border-blue-100">
                                <tr><th className="px-6 py-4">No.Bukti</th><th className="px-6 py-4">Tgl</th><th className="px-6 py-4">Tipe</th><th className="px-6 py-4 min-w-[150px]">Barang</th><th className="px-6 py-4 text-right">Aksi</th></tr>
                            </thead>
                            <tbody>
                                {recentTransactions.length === 0 ? <tr><td colSpan="5" className="px-6 py-12 text-center text-slate-400 italic">Belum ada aktivitas.</td></tr> : recentTransactions.map((tx) => (
                                    <tr key={tx.id} className="border-b border-slate-50 hover:bg-blue-50/50 transition">
                                        <td className="px-6 py-4 text-xs font-mono font-bold text-slate-500">{tx.nomorBukti ? tx.nomorBukti.split('/')[0] : '-'}..</td>
                                        <td className="px-6 py-4 whitespace-nowrap text-xs">{tx.tanggal}</td>
                                        <td className="px-6 py-4"><span className={`px-3 py-1 rounded-full text-[10px] font-bold shadow-sm ${tx.type === 'in' ? 'bg-green-100 text-green-800' : 'bg-red-100 text-red-800'}`}>{tx.type === 'in' ? 'MASUK' : 'KELUAR'}</span></td>
                                        <td className="px-6 py-4 font-medium text-slate-800 flex items-center gap-2">
                                            {tx.image && <img src={tx.image} className="w-8 h-8 rounded-md border bg-white object-cover shadow-sm" />}
                                            <span>{tx.items && tx.items.length > 1 ? <span className="italic text-slate-500">{tx.items.length} Macam Barang...</span> : (tx.items ? tx.items[0].namaBarang : tx.namaBarang)}</span>
                                        </td>
                                        <td className="px-6 py-4 text-right"><span className="text-xs text-slate-400 italic truncate max-w-[100px] block text-right">{tx.keterangan || '-'}</span></td>
                                    </tr>
                                ))}
                            </tbody>
                        </table>
                    </div>
                </div>
            </div>
        );

    // --- TRANSACTION FORM ---
    const TransactionForm = ({ type, onSubmit, onUpdate, history, onDelete, onPrint, existingItems, stockData, initialData }) => {
        const isInput = type === 'in';
        const [cart, setCart] = useState([]);
        const fileInputRef = useRef(null);
        const [editingId, setEditingId] = useState(null); 
        const [currentItem, setCurrentItem] = useState({ namaBarang: '', satuan: 'Pcs', jumlah: '', keterangan: '-', image: null });
        const [txData, setTxData] = useState({ tanggal: new Date().toISOString().split('T')[0], rekanan: '', unitKerja: '' });
        const [deleteConfirmId, setDeleteConfirmId] = useState(null);

        const selectedItemStock = useMemo(() => {
            if (!currentItem.namaBarang) return null;
            const item = stockData.find(s => s.name.toLowerCase() === currentItem.namaBarang.toLowerCase());
            return item ? item.current : 0;
        }, [currentItem.namaBarang, stockData]);

        useEffect(() => {
            if (initialData) {
                setEditingId(initialData.id);
                setTxData({ 
                    tanggal: initialData.tanggal, 
                    rekanan: initialData.rekanan || '', 
                    unitKerja: initialData.unitKerja || '' 
                });
                if (initialData.items && initialData.items.length > 0) {
                    setCart(initialData.items);
                } else {
                    setCart([{
                        id: Date.now(),
                        namaBarang: initialData.namaBarang,
                        jumlah: initialData.jumlah,
                        satuan: initialData.satuan,
                        keterangan: initialData.keterangan,
                        image: initialData.image
                    }]);
                }
                window.scrollTo({ top: 0, behavior: 'smooth' });
            }
        }, [initialData]);

        const handleAddItem = () => {
            if (!currentItem.namaBarang || !currentItem.jumlah) { alert("Mohon isi Nama Barang dan Jumlah."); return; }
            if (!isInput) {
                const inCart = cart.filter(c => c.namaBarang === currentItem.namaBarang).reduce((acc, curr) => acc + parseInt(curr.jumlah), 0);
                const totalRequest = parseInt(currentItem.jumlah) + inCart;
                const available = selectedItemStock !== null ? selectedItemStock : 0;
                if (available < totalRequest) {
                     if(!confirm(`PERINGATAN: Stok "${currentItem.namaBarang}" hanya tersisa ${available}. \nPermintaan total: ${totalRequest}. \nStok akan menjadi minus (${available - totalRequest}). Lanjutkan?`)) return; 
                }
            }
            setCart([...cart, { ...currentItem, id: Date.now() }]);
            setCurrentItem({ namaBarang: '', satuan: 'Pcs', jumlah: '', keterangan: '-', image: null });
            if(fileInputRef.current) fileInputRef.current.value = "";
        };

        const handleRemoveFromCart = (id) => setCart(cart.filter(item => item.id !== id));

        const handleLocalEditClick = (tx) => {
             setEditingId(tx.id);
            setTxData({ tanggal: tx.tanggal, rekanan: tx.rekanan || '', unitKerja: tx.unitKerja || '' });
            if (tx.items && tx.items.length > 0) setCart(tx.items);
            else setCart([{ id: Date.now(), namaBarang: tx.namaBarang, jumlah: tx.jumlah, satuan: tx.satuan, keterangan: tx.keterangan, image: tx.image }]);
            window.scrollTo({ top: 0, behavior: 'smooth' });
        }

        const handleCancelEdit = () => {
            setEditingId(null); setCart([]);
            setTxData({ tanggal: new Date().toISOString().split('T')[0], rekanan: '', unitKerja: '' });
            setCurrentItem({ namaBarang: '', satuan: 'Pcs', jumlah: '', keterangan: '-', image: null });
        };

        const handleSubmit = (e) => {
            e.preventDefault();
            if (cart.length === 0) { alert("Mohon tambah minimal satu barang ke daftar."); return; }
            const payload = { ...txData, items: cart, namaBarang: cart[0].namaBarang, jumlah: cart[0].jumlah, satuan: cart[0].satuan, keterangan: cart[0].keterangan, image: cart[0].image };
            if (editingId) { onUpdate(editingId, payload); handleCancelEdit(); } 
            else { onSubmit(type, payload); setCart([]); setTxData(prev => ({ ...prev, rekanan: '', unitKerja: '' })); }
        };

        const handleNameChange = (e) => {
            const val = e.target.value;
            const unit = detectUnit(val);
            const matchedItem = existingItems.find(item => item.name.toLowerCase() === val.toLowerCase());
            const itemInStock = stockData.find(s => s.name.toLowerCase() === val.toLowerCase());
            let inheritedImage = currentItem.image;
            if (!isInput && !inheritedImage && itemInStock && itemInStock.image) { inheritedImage = itemInStock.image; }
            const finalUnit = matchedItem ? matchedItem.unit : (itemInStock ? itemInStock.unit : unit);
            setCurrentItem(prev => ({ ...prev, namaBarang: val, satuan: finalUnit, image: inheritedImage || prev.image }));
        };

        const handleImageUpload = (e) => {
            const file = e.target.files[0];
            if (!file) return;
            const reader = new FileReader();
            reader.onload = (event) => {
                const img = new Image();
                img.onload = () => {
                    const canvas = document.createElement('canvas');
                    const MAX_WIDTH = 300; const scaleSize = MAX_WIDTH / img.width;
                    canvas.width = MAX_WIDTH; canvas.height = img.height * scaleSize;
                    const ctx = canvas.getContext('2d'); ctx.drawImage(img, 0, 0, canvas.width, canvas.height);
                    setCurrentItem(prev => ({ ...prev, image: canvas.toDataURL('image/jpeg', 0.7) }));
                }
                img.src = event.target.result;
            }
            reader.readAsDataURL(file);
        };

        return (
            <div className="grid grid-cols-1 lg:grid-cols-3 gap-6">
                <div className="lg:col-span-1">
                    <div className={`p-5 md:p-6 rounded-2xl shadow-lg border ${editingId ? 'bg-yellow-50 border-yellow-200' : 'bg-white border-blue-100'} sticky top-6`}>
                        <h3 className="text-lg font-bold mb-6 border-b border-slate-100 pb-3 text-slate-800 flex items-center justify-between">
                            <span className="flex items-center gap-2"><Icon name={isInput ? 'in' : 'out'} className={isInput ? 'text-green-600' : 'text-red-600'} />{editingId ? 'Ubah Transaksi' : (isInput ? 'Input Masuk' : 'Input Keluar')}</span>
                            {editingId && <span className="text-[10px] bg-yellow-200 text-yellow-800 px-2 py-1 rounded-full font-bold shadow-sm">Mode Edit</span>}
                        </h3>
                        <div className="space-y-4">
                            <div className="bg-slate-50 p-4 rounded-xl border border-slate-200">
                                <label className="block text-xs font-bold text-slate-400 uppercase mb-3">Info Transaksi</label>
                                <Input label="Tanggal" type="date" value={txData.tanggal} onChange={(e) => setTxData({...txData, tanggal: e.target.value})} required />
                                <div className="mt-3">
                                    <datalist id="unitOptions">
                                        {REFERENCE_UNITS_RAW.map((unit, idx) => <option key={idx} value={unit} />)}
                                    </datalist>
                                    <Input label={isInput ? "Toko / Rekanan" : "Unit Kerja Penerima"} value={isInput ? txData.rekanan : txData.unitKerja} onChange={(e) => isInput ? setTxData({...txData, rekanan: e.target.value}) : setTxData({...txData, unitKerja: e.target.value})} placeholder={isInput ? "Nama Toko" : "Pilih/Ketik Unit Kerja"} list={!isInput ? "unitOptions" : undefined} />
                                </div>
                            </div>
                            <div className="p-4 border rounded-xl border-slate-200 bg-white">
                                <label className="block text-xs font-bold text-slate-400 uppercase mb-3">Detail Barang</label>
                                <datalist id="itemOptions">{existingItems.map((item, idx) => <option key={idx} value={item.name} />)}</datalist>
                                <div className="space-y-3">
                                    <div><label className="block mb-1 text-sm font-medium text-slate-600">Nama Barang</label><input type="text" list="itemOptions" className="w-full border border-gray-300 rounded-lg p-2.5 text-sm focus:ring-2 focus:ring-blue-500 focus:border-blue-500 outline-none" value={currentItem.namaBarang} onChange={handleNameChange} placeholder={isInput ? "Ketik nama barang baru..." : "Pilih barang dari stok..."} autoComplete="off"/>
                                    {!isInput && currentItem.namaBarang && <p className={`text-xs mt-1 ${selectedItemStock > 0 ? 'text-green-600' : 'text-red-500'} font-bold flex items-center gap-1`}><Icon name="box" size={12}/> Stok Tersedia: {selectedItemStock !== null ? selectedItemStock : 0} {currentItem.satuan}</p>}</div>
                                    <div className="grid grid-cols-2 gap-3">
                                        <Input label="Jumlah" type="number" value={currentItem.jumlah} onChange={(e) => setCurrentItem({...currentItem, jumlah: e.target.value})} />
                                        <div>
                                            <label className="block mb-1 text-sm font-medium text-slate-600">Satuan</label>
                                            <select className="w-full border border-gray-300 rounded-lg p-2.5 text-sm bg-white focus:ring-2 focus:ring-blue-500 outline-none" value={currentItem.satuan} onChange={(e) => setCurrentItem({...currentItem, satuan: e.target.value})}>
                                                <option>Pcs</option><option>Rim</option><option>Box</option><option>Unit</option><option>Botol</option><option>Pack</option><option>Buah</option><option>Lembar</option><option>Dus</option><option>Kotak</option><option>Batang</option><option>Rol</option><option>Set</option><option>Buku</option><option>Meter</option><option>Lusin</option><option>Block</option><option>Eks</option><option>Kaleng</option>
                                            </select>
                                        </div>
                                    </div>
                                    {isInput && (<div><label className="block mb-1 text-sm font-medium text-slate-600 flex items-center gap-2"><Icon name="camera" size={14}/> Foto</label><input type="file" accept="image/*" ref={fileInputRef} onChange={handleImageUpload} className="block w-full text-xs text-slate-500 file:mr-2 file:py-2 file:px-4 file:rounded-full file:border-0 file:text-xs file:font-semibold file:bg-blue-50 file:text-blue-700 hover:file:bg-blue-100" /></div>)}
                                    <Input label="Keterangan" value={currentItem.keterangan} onChange={(e) => setCurrentItem({...currentItem, keterangan: e.target.value})} />
                                    <button type="button" onClick={handleAddItem} className="w-full btn-3d bg-blue-500 border-blue-700 text-white font-bold py-2.5 rounded-lg flex items-center justify-center gap-2 text-sm mt-2"><Icon name="plus" size={18}/> Tambah ke Daftar</button>
                                </div>
                            </div>
                            {cart.length > 0 && (
                                <div className="bg-yellow-50 p-4 rounded-xl border-2 border-yellow-200 border-dashed">
                                    <h4 className="font-bold text-xs text-yellow-700 mb-2 uppercase tracking-wide">Keranjang ({cart.length} Item)</h4>
                                    <div className="max-h-40 overflow-y-auto space-y-2 pr-1">
                                        {cart.map((item) => (
                                            <div key={item.id} className="bg-white p-2.5 rounded-lg border border-yellow-100 shadow-sm flex justify-between items-center text-sm group">
                                                <div><span className="font-bold block text-slate-800">{item.namaBarang}</span><span className="text-xs text-slate-500 font-mono">{item.jumlah} {item.satuan}</span></div>
                                                <button onClick={() => handleRemoveFromCart(item.id)} className="text-red-400 hover:text-red-600 p-1 bg-red-50 rounded-md opacity-0 group-hover:opacity-100 transition"><Icon name="trash" size={14}/></button>
                                            </div>
                                        ))}
                                    </div>
                                </div>
                            )}
                            <div className="flex gap-3 pt-2">
                                <button type="button" onClick={handleSubmit} className={`flex-1 btn-3d text-white font-bold py-3 px-4 rounded-xl shadow-lg ${editingId ? 'bg-yellow-500 border-yellow-700' : (isInput ? 'bg-green-500 border-green-700' : 'bg-red-500 border-red-700')}`}>
                                    {editingId ? 'UPDATE DATA' : 'SIMPAN DATA'}
                                </button>
                                {editingId && <button type="button" onClick={handleCancelEdit} className="btn-3d bg-slate-200 border-slate-400 text-slate-600 font-bold py-3 px-4 rounded-xl">Batal</button>}
                            </div>
                        </div>
                    </div>
                </div>
                <div className="lg:col-span-2">
                    <div className="bg-white rounded-2xl shadow-lg border border-slate-200 overflow-hidden">
                        <div className="p-5 bg-white border-b border-slate-100 flex justify-between items-center">
                            <h3 className="font-bold text-slate-700 text-lg">Riwayat Transaksi</h3>
                            <span className="text-xs font-bold text-slate-500 bg-slate-100 px-3 py-1 rounded-full border border-slate-200">{history.length} Data</span>
                        </div>
                        <div className="overflow-x-auto">
                            <table className="w-full text-sm text-left text-slate-600">
                                <thead className="text-xs text-slate-400 uppercase bg-slate-50 border-b border-slate-100">
                                    <tr><th className="px-6 py-4 whitespace-nowrap">No.Bukti</th><th className="px-6 py-4">Tgl</th><th className="px-6 py-4">{isInput ? 'Toko' : 'Unit'}</th><th className="px-6 py-4">Barang</th><th className="px-6 py-4 text-right">Aksi</th></tr>
                                </thead>
                                <tbody>
                                    {history.map((tx) => (
                                        <tr key={tx.id} className={`border-b border-slate-50 hover:bg-blue-50 transition ${editingId === tx.id ? 'bg-yellow-50' : ''}`}>
                                            <td className="px-6 py-4 text-xs font-mono font-bold text-slate-500">{tx.nomorBukti ? tx.nomorBukti.split('/')[0] : '-'}..</td>
                                            <td className="px-6 py-4 whitespace-nowrap">{tx.tanggal}</td>
                                            <td className="px-6 py-4">{isInput ? tx.rekanan : tx.unitKerja}</td>
                                            <td className="px-6 py-4 font-medium text-slate-800">
                                                {tx.items && tx.items.length > 1 ? <div className="flex items-center gap-2"><span className="bg-blue-100 text-blue-700 text-[10px] font-bold px-2 py-0.5 rounded-full">{tx.items.length} Item</span> <span className="text-slate-500 italic text-xs">{tx.items[0].namaBarang}...</span></div> : <span>{tx.items ? tx.items[0].namaBarang : tx.namaBarang} <span className="text-slate-400 font-normal text-xs">({tx.items ? tx.items[0].jumlah : tx.jumlah})</span></span>}
                                            </td>
                                            <td className="px-6 py-4 text-right space-x-1 whitespace-nowrap">
                                                {deleteConfirmId === tx.id ? (
                                                    <div className="flex gap-1 justify-end"><button onClick={() => { onDelete(tx.id); setDeleteConfirmId(null); }} className="bg-red-500 text-white px-2 py-1 rounded text-[10px] font-bold">Ya</button><button onClick={() => setDeleteConfirmId(null)} className="bg-gray-300 text-slate-700 px-2 py-1 rounded text-[10px]">Batal</button></div>
                                                ) : (
                                                    <div className="flex justify-end gap-1">
                                                        <button onClick={() => onPrint(tx)} className="p-2 rounded-lg bg-blue-50 text-blue-600 hover:bg-blue-100 border border-blue-200 transition shadow-sm" title="Print"><Icon name="printer" size={16} /></button>
                                                        <button onClick={() => handleLocalEditClick(tx)} className="p-2 rounded-lg bg-yellow-50 text-yellow-600 hover:bg-yellow-100 border border-yellow-200 transition shadow-sm" title="Edit"><Icon name="edit" size={16} /></button>
                                                        <button onClick={() => setDeleteConfirmId(tx.id)} className="p-2 rounded-lg bg-red-50 text-red-600 hover:bg-red-100 border border-red-200 transition shadow-sm" title="Hapus"><Icon name="trash" size={16} /></button>
                                                    </div>
                                                )}
                                            </td>
                                        </tr>
                                    ))}
                                </tbody>
                            </table>
                        </div>
                    </div>
                </div>
            </div>
        );
    };

    const SetupForm = ({ config, setConfig }) => {
        const handleChange = (e) => { setConfig({ ...config, [e.target.name]: e.target.value }); };
        const handleLogoUpload = (e) => {
            const file = e.target.files[0];
            if (!file) return;
            const reader = new FileReader();
            reader.onload = (event) => {
                const img = new Image();
                img.onload = () => {
                    const canvas = document.createElement('canvas');
                    const MAX_SIZE = 150; 
                    let width = img.width; let height = img.height;
                    if (width > height) { if (width > MAX_SIZE) { height *= MAX_SIZE / width; width = MAX_SIZE; } } else { if (height > MAX_SIZE) { width *= MAX_SIZE / height; height = MAX_SIZE; } }
                    canvas.width = width; canvas.height = height;
                    const ctx = canvas.getContext('2d');
                    ctx.drawImage(img, 0, 0, width, height);
                    setConfig({ ...config, logo: canvas.toDataURL('image/png') });
                }
                img.src = event.target.result;
            }
            reader.readAsDataURL(file);
        };

        return (
            <div className="bg-white p-8 rounded-2xl shadow-lg border border-slate-200 max-w-4xl mx-auto">
                <h3 className="text-xl font-bold mb-8 border-b border-slate-100 pb-4 text-slate-800 flex items-center gap-3"><div className="p-2 bg-blue-100 rounded-lg text-blue-600"><Icon name="settings" size={24}/></div> Pengaturan Instansi & Pengguna</h3>
                <div className="grid grid-cols-1 md:grid-cols-2 gap-6">
                    <Input label="Pemda" name="pemda" value={config.pemda} onChange={handleChange} />
                    <Input label="Nama Sekolah" name="sekolah" value={config.sekolah} onChange={handleChange} />
                    <div className="md:col-span-2 bg-slate-50 p-4 rounded-xl border border-slate-200">
                        <label className="block mb-2 text-sm font-bold text-slate-600">Logo Sekolah</label>
                        <div className="flex items-center gap-4">
                            {config.logo ? <div className="relative w-20 h-20 border-2 border-white shadow-md rounded-xl bg-white flex-shrink-0 overflow-hidden"><img src={config.logo} alt="Logo" className="w-full h-full object-contain p-2" /><button onClick={() => setConfig({...config, logo: null})} className="absolute top-1 right-1 bg-red-500 text-white rounded-full p-1 shadow hover:bg-red-600"><Icon name="x" size={12} /></button></div> : <div className="w-20 h-20 border-2 border-dashed border-slate-300 rounded-xl flex flex-col items-center justify-center text-slate-400 text-xs text-center flex-shrink-0 bg-white"><Icon name="camera" size={20}/><span className="mt-1">Upload</span></div>}
                            <div className="flex-1"><input type="file" accept="image/*" onChange={handleLogoUpload} className="block w-full text-sm text-slate-500 file:mr-4 file:py-2 file:px-4 file:rounded-full file:border-0 file:text-sm file:font-semibold file:bg-blue-50 file:text-blue-700 hover:file:bg-blue-100 cursor-pointer" /><p className="text-xs text-slate-400 mt-2">Format: PNG/JPG. Max otomatis di-resize.</p></div>
                        </div>
                    </div>
                    <div className="md:col-span-2"><Input label="Alamat Sekolah" name="alamat" value={config.alamat} onChange={handleChange} /></div>
                    <div className="md:col-span-2 grid grid-cols-1 md:grid-cols-2 gap-6 border-t border-slate-100 pt-6">
                        <Input label="Jabatan Atasan (Cth: Kepala Sekolah)" name="jabatanAtasan" value={config.jabatanAtasan} onChange={handleChange} />
                        <Input label="Kepala Sekolah SMAN 9 Mataram" name="atasan" value={config.atasan} onChange={handleChange} />
                        <Input label="NIP Kepala Sekolah" name="nipAtasan" value={config.nipAtasan} onChange={handleChange} />
                        <Input label="Nama Penyimpan Barang" name="penyimpan" value={config.penyimpan} onChange={handleChange} />
                        <Input label="NIP Penyimpan" name="nipPenyimpan" value={config.nipPenyimpan} onChange={handleChange} />
                    </div>
                    <Input label="Bulan Pengadaan" name="bulanPengadaan" value={config.bulanPengadaan} onChange={handleChange} placeholder="Contoh: November 2025" />
                    <Input label="Tanggal Laporan Default" type="date" name="tanggalLapor" value={config.tanggalLapor} onChange={handleChange} />
                </div>
            </div>
        );
    };

    const App = () => {
        const [activeTab, setActiveTab] = useState('home');
        const [reportSubTab, setReportSubTab] = useState('stock'); // 'stock' or 'history'
        const [isSidebarOpen, setSidebarOpen] = useState(false);
        const [previousTab, setPreviousTab] = useState('home');
        const [filterType, setFilterType] = useState('all'); // for history report
        const [periodFilter, setPeriodFilter] = useState('monthly'); // for history report
        const [isLoading, setIsLoading] = useState(false);
        const [transactions, setTransactions] = useState([]);
        
        // State untuk konfirmasi hapus (ditambahkan untuk memperbaiki error)
        const [deleteConfirmId, setDeleteConfirmId] = useState(null);
        
        // State untuk kirim data edit ke TransactionForm (ditambahkan)
        const [transactionToEdit, setTransactionToEdit] = useState(null);

        const [config, setConfig] = useState({
            pemda: "Provinsi Nusa Tenggara Barat",
            sekolah: "SMAN 9 Mataram",
            alamat: "Jl. Pejanggik 28 Mataram",
            penyimpan: "MOH. HELMY ADHA",
            nipPenyimpan: "",
            atasan: "NENGAH ISTIQOMAH,M.Pd",
            nipAtasan: "19721216 200604 2 014",
            jabatanAtasan: "Kepala Sekolah",
            bulanPengadaan: "November 2025",
            tanggalLapor: new Date().toISOString().split('T')[0],
            logo: null,
            googleSheetUrl: ""
        });
        const [printData, setPrintData] = useState(null);

        useEffect(() => {
            const savedConfig = localStorage.getItem('simantap_config');
            if (savedConfig) {
                const parsedConfig = JSON.parse(savedConfig);
                if (!parsedConfig.jabatanAtasan) parsedConfig.jabatanAtasan = "Kepala Sekolah";
                setConfig(parsedConfig);
                if (parsedConfig.googleSheetUrl) {
                    fetchFromSheet(parsedConfig.googleSheetUrl);
                } else {
                    const savedTx = localStorage.getItem('simantap_transactions');
                    if (savedTx) setTransactions(JSON.parse(savedTx));
                }
            } else {
                 const savedTx = localStorage.getItem('simantap_transactions');
                 if (savedTx) setTransactions(JSON.parse(savedTx));
            }
        }, []);

        useEffect(() => { localStorage.setItem('simantap_config', JSON.stringify(config)); }, [config]);
        useEffect(() => { localStorage.setItem('simantap_transactions', JSON.stringify(transactions)); }, [transactions]);

        const fetchFromSheet = async (url) => {
            setIsLoading(true);
            try {
                const response = await fetch(`${url}?action=read`);
                const result = await response.json();
                if (result.status === 'success') {
                    if(result.data.length > 0) setTransactions(result.data);
                } else {
                    console.error("Sheet Read Error:", result.message);
                }
            } catch (error) {
                console.error("Fetch Error:", error);
            } finally {
                setIsLoading(false);
            }
        };

        const saveToSheet = async (newTransactions) => {
            if (!config.googleSheetUrl) return; 
            setIsLoading(true);
            try {
                const payload = { action: 'sync', data: newTransactions };
                await fetch(config.googleSheetUrl, {
                    method: 'POST',
                    body: JSON.stringify(payload)
                });
            } catch (error) {
                console.error("Save to Sheet Error:", error);
                alert("Gagal sinkronisasi ke Cloud. Data tersimpan di lokal.");
            } finally {
                setIsLoading(false);
            }
        };
        
        const handleConfigChange = (newConfig) => {
            setConfig(newConfig);
            if (newConfig.googleSheetUrl && newConfig.googleSheetUrl !== config.googleSheetUrl) {
                fetchFromSheet(newConfig.googleSheetUrl);
            }
        };

        const handleAddTransaction = (type, data) => {
            const dateObj = new Date(data.tanggal);
            const month = dateObj.getMonth();
            const year = dateObj.getFullYear();
            
            const countInType = transactions.filter(t => {
                const tDate = new Date(t.tanggal);
                return t.type === type && tDate.getMonth() === month && tDate.getFullYear() === year;
            }).length;
            
            const sequence = String(countInType + 1).padStart(3, '0');
            const romans = ["I", "II", "III", "IV", "V", "VI", "VII", "VIII", "IX", "X", "XI", "XII"];
            const monthRoman = romans[month];
            
            const code = type === 'in' ? 'BM' : 'BK';
            const nomorBukti = `${sequence}/${code}/SARPRAS/SMAN9/${monthRoman}/${year}`;
            
            const newTx = { id: Date.now(), nomorBukti, type, ...data };
            const updatedTx = [newTx, ...transactions];
            setTransactions(updatedTx);
            saveToSheet(updatedTx);
            setActiveTab('report');
        };

        const handleUpdateTransaction = (id, updatedData) => {
            const updatedTx = transactions.map(t => t.id === id ? { ...t, ...updatedData } : t);
            setTransactions(updatedTx);
            saveToSheet(updatedTx);
        };

        const handleDelete = (id) => {
            const updatedTx = transactions.filter(t => t.id !== id);
            setTransactions(updatedTx);
            saveToSheet(updatedTx);
            setDeleteConfirmId(null); 
        };

        const handlePrint = (tx) => {
            setPrintData(tx); // Single object for receipt
            setPreviousTab(activeTab);
            setActiveTab('preview');
        };
        
        const handlePrintReport = (filteredTx) => {
            setPrintData(filteredTx); // Array for report list
            setPreviousTab(activeTab);
            setActiveTab('preview');
        }

        const handleEditClickApp = (tx) => {
            setTransactionToEdit(tx);
            setActiveTab(tx.type === 'in' ? 'in' : 'out');
            window.scrollTo({ top: 0, behavior: 'smooth' });
        };

        const exportToCSV = () => {
            let csvContent = "data:text/csv;charset=utf-8,ID,No.Bukti,Tanggal,Tipe,Sumber/Tujuan,Nama Barang,Satuan,Jumlah,Keterangan\n";
            transactions.forEach(row => {
                const dest = row.type === 'in' ? row.rekanan : row.unitKerja;
                if(row.items && row.items.length > 0) {
                    row.items.forEach(item => {
                        csvContent += `${row.id},${row.nomorBukti || '-'},${row.tanggal},${row.type === 'in' ? 'MASUK' : 'KELUAR'},${dest},${item.namaBarang},${item.satuan},${item.jumlah},${item.keterangan}\n`;
                    });
                } else {
                    csvContent += `${row.id},${row.nomorBukti || '-'},${row.tanggal},${row.type === 'in' ? 'MASUK' : 'KELUAR'},${dest},${row.namaBarang},${row.satuan},${row.jumlah},${row.keterangan}\n`;
                }
            });
            const encodedUri = encodeURI(csvContent);
            const link = document.createElement("a");
            link.setAttribute("href", encodedUri);
            link.setAttribute("download", "simantap_data_log.csv");
            document.body.appendChild(link);
            link.click();
            document.body.removeChild(link);
        };

        const handleGlobalLogoUpload = (e) => {
            const file = e.target.files[0];
            if (!file) return;
            const reader = new FileReader();
            reader.onload = (event) => {
                const img = new Image();
                img.onload = () => {
                    const canvas = document.createElement('canvas');
                    const MAX_SIZE = 150; 
                    let width = img.width; let height = img.height;
                    if (width > height) { if (width > MAX_SIZE) { height *= MAX_SIZE / width; width = MAX_SIZE; } } else { if (height > MAX_SIZE) { width *= MAX_SIZE / height; height = MAX_SIZE; } }
                    canvas.width = width; canvas.height = height;
                    const ctx = canvas.getContext('2d');
                    ctx.drawImage(img, 0, 0, width, height);
                    setConfig(prev => ({ ...prev, logo: canvas.toDataURL('image/png') }));
                }
                img.src = event.target.result;
            }
            reader.readAsDataURL(file);
        };

        const inventoryReport = useMemo(() => {
            const stock = {};
            const processItem = (name, qty, type, unit, img) => {
                if (!stock[name]) stock[name] = { name, unit, in: 0, out: 0, current: 0, image: null };
                const q = parseInt(qty) || 0;
                if (type === 'in') { stock[name].in += q; if(img) stock[name].image = img; } 
                else { stock[name].out += q; }
                stock[name].current = stock[name].in - stock[name].out;
            };
            transactions.forEach(tx => {
                if(tx.items && tx.items.length > 0) { tx.items.forEach(item => processItem(item.namaBarang, item.jumlah, tx.type, item.satuan, item.image)); } 
                else { processItem(tx.namaBarang, tx.jumlah, tx.type, tx.satuan, tx.image); }
            });
            return Object.values(stock);
        }, [transactions]);

        const uniqueItems = useMemo(() => {
            const items = new Map();
            REFERENCE_DB_RAW.forEach(rawName => {
                let unit = detectUnit(rawName); 
                items.set(rawName, { unit });
            });
            transactions.forEach(tx => {
                if(tx.items) { tx.items.forEach(i => items.set(i.namaBarang, { unit: i.satuan })); } else { items.set(tx.namaBarang, { unit: tx.satuan }); }
            });
            return Array.from(items).map(([name, val]) => ({ name, unit: val.unit }));
        }, [transactions]);

        // 2. UNTUK BARANG KELUAR: Gunakan HANYA Barang yang ada di Inventory (Pernah Masuk / Stok > 0)
        const availableItemsForOutput = useMemo(() => {
            return inventoryReport.filter(i => i.in > 0).map(i => ({ name: i.name, unit: i.unit }));
        }, [inventoryReport]);

        const dashboardStats = useMemo(() => ({
            totalItems: inventoryReport.length,
            inTx: transactions.filter(t => t.type === 'in').length,
            outTx: transactions.filter(t => t.type === 'out').length,
            lowStock: inventoryReport.filter(i => i.current <= 5).length
        }), [inventoryReport, transactions]);

        const filteredHistory = useMemo(() => {
            const now = new Date();
            const today = new Date(now.getFullYear(), now.getMonth(), now.getDate());
            
            let filtered = transactions;

            if (filterType !== 'all') {
                filtered = filtered.filter(t => t.type === (filterType === 'masuk' ? 'in' : 'out'));
            }

            if (periodFilter === 'daily') {
                filtered = filtered.filter(t => {
                    const tDate = new Date(t.tanggal);
                    return tDate.getDate() === today.getDate() && tDate.getMonth() === today.getMonth() && tDate.getFullYear() === today.getFullYear();
                });
            } else if (periodFilter === 'weekly') {
                const dayOfWeek = today.getDay() || 7; 
                const startOfWeek = new Date(today);
                startOfWeek.setDate(today.getDate() - dayOfWeek + 1);
                const endOfWeek = new Date(today);
                endOfWeek.setDate(today.getDate() - dayOfWeek + 7);
                
                filtered = filtered.filter(t => {
                    const tDate = new Date(t.tanggal);
                    return tDate >= startOfWeek && tDate <= endOfWeek;
                });
            } else if (periodFilter === 'monthly') {
                filtered = filtered.filter(t => {
                    const tDate = new Date(t.tanggal);
                    return tDate.getMonth() === today.getMonth() && tDate.getFullYear() === today.getFullYear();
                });
            }

            return filtered;
        }, [transactions, filterType, periodFilter]);

        return (
            <div className="min-h-screen flex flex-col font-sans bg-slate-50 text-slate-900">
                {isLoading && <LoadingOverlay text="Menghubungkan ke Cloud..." />}
                <div className="flex flex-1 h-screen overflow-hidden">
                    {isSidebarOpen && <div className="fixed inset-0 bg-black/50 z-20 md:hidden" onClick={() => setSidebarOpen(false)} />}
                    {activeTab !== 'preview' && (
                        <aside className={`fixed inset-y-0 left-0 z-30 w-64 bg-slate-800 text-white flex flex-col shadow-2xl transition-transform duration-300 ease-in-out no-print ${isSidebarOpen ? 'translate-x-0' : '-translate-x-full'} md:relative md:translate-x-0`}>
                            <div className="p-6 border-b border-slate-700 bg-slate-900 flex items-center gap-3">
                                <label className="cursor-pointer relative group flex-shrink-0">
                                    <input type="file" accept="image/*" onChange={handleGlobalLogoUpload} className="hidden" />
                                    {config.logo ? <img src={config.logo} alt="Logo" className="w-12 h-12 object-contain bg-white rounded-lg p-1" /> : <div className="w-12 h-12 bg-slate-700 rounded-lg flex items-center justify-center text-[10px] text-slate-400 group-hover:bg-slate-600 transition">Upload</div>}
                                    <div className="absolute inset-0 bg-black/50 rounded-lg flex items-center justify-center opacity-0 group-hover:opacity-100 transition"><Icon name="camera" size={16} className="text-white" /></div>
                                </label>
                                <div className="flex-1 min-w-0">
                                    <h1 className="text-xl md:text-2xl font-bold text-white tracking-tighter truncate">SIMPEL-9</h1>
                                    <p className="text-[10px] md:text-xs text-slate-400 mt-1 truncate">By : imejlites</p>
                                </div>
                                <button onClick={() => setSidebarOpen(false)} className="md:hidden text-slate-400 hover:text-white"><Icon name="x" /></button>
                            </div>
                            <nav className="flex-1 p-4 space-y-2 overflow-y-auto bg-slate-800">
                                <div className="text-xs font-bold text-slate-500 uppercase px-4 py-2 mt-2">Menu Utama</div>
                                <NavButton active={activeTab==='home'} onClick={()=>{setActiveTab('home'); setSidebarOpen(false);}} icon="home" label="Beranda" />
                                <NavButton active={activeTab==='report'} onClick={()=>{setActiveTab('report'); setSidebarOpen(false);}} icon="fileText" label="Laporan Data" />
                                <div className="text-xs font-bold text-slate-500 uppercase px-4 py-2 mt-6">Transaksi</div>
                                <NavButton active={activeTab==='in'} onClick={()=>{setActiveTab('in'); setSidebarOpen(false);}} icon="in" label="Barang Masuk" />
                                <NavButton active={activeTab==='out'} onClick={()=>{setActiveTab('out'); setSidebarOpen(false);}} icon="out" label="Barang Keluar" />
                                <div className="text-xs font-bold text-slate-500 uppercase px-4 py-2 mt-6">Sistem</div>
                                <NavButton active={activeTab==='setup'} onClick={()=>{setActiveTab('setup'); setSidebarOpen(false);}} icon="settings" label="Pengaturan" />
                            </nav>
                            <div className="p-4 text-xs text-slate-500 text-center border-t border-slate-700 bg-slate-900">&copy; 2025 SMAN 9 Mataram</div>
                        </aside>
                    )}
                    <main className={`flex-1 overflow-y-auto flex flex-col ${activeTab === 'preview' ? 'bg-slate-200' : 'bg-slate-50'}`}>
                        {activeTab !== 'preview' && (
                            <header className="bg-white shadow-sm border-b border-slate-200 p-4 md:p-6 flex justify-between items-center sticky top-0 z-10 no-print">
                                <div className="flex items-center gap-3">
                                    <button onClick={() => setSidebarOpen(true)} className="md:hidden p-2 text-slate-600 hover:bg-slate-100 rounded-lg"><Icon name="menu" /></button>
                                    <div>
                                        <h2 className="text-lg md:text-2xl font-bold text-slate-800">
                                            {activeTab === 'home' && 'Dashboard'}
                                            {activeTab === 'report' && 'Laporan & Stok'}
                                            {activeTab === 'in' && 'Penerimaan'}
                                            {activeTab === 'out' && 'Pengeluaran'}
                                            {activeTab === 'setup' && 'Pengaturan'}
                                        </h2>
                                        <p className="text-[10px] md:text-sm text-slate-500 hidden md:block">Periode: {config.bulanPengadaan}</p>
                                    </div>
                                </div>
                                <div className="flex items-center gap-4">
                                    <div className={`px-3 py-1 rounded-full text-[10px] font-bold flex items-center gap-1 border ${config.googleSheetUrl ? 'bg-green-50 text-green-700 border-green-200' : 'bg-slate-50 text-slate-500 border-slate-200'}`}>
                                        <span className={`w-2 h-2 rounded-full ${config.googleSheetUrl ? 'bg-green-500 animate-pulse' : 'bg-slate-400'}`}></span>
                                        {config.googleSheetUrl ? 'Cloud Sync' : 'Local Mode'}
                                    </div>
                                    <div className="text-right text-xs md:text-sm border-l border-slate-200 pl-4"><p className="font-bold text-slate-700 truncate max-w-[100px] md:max-w-none">{config.penyimpan}</p><p className="text-slate-500 text-[10px] md:text-xs">NIP. {config.nipPenyimpan}</p></div>
                                </div>
                            </header>
                        )}
                        <div className={`${activeTab === 'preview' ? 'p-4 md:p-8 flex justify-center' : 'p-4 md:p-6 max-w-7xl mx-auto pb-20 w-full'}`}>
                            {activeTab === 'home' && <DashboardHome stats={dashboardStats} recentTransactions={transactions.slice(0, 5)} onNavigate={setActiveTab} config={config} />}
                            
                            {activeTab === 'setup' && (
                                <div className="bg-white p-8 rounded-2xl shadow-lg border border-slate-200 max-w-4xl mx-auto space-y-8">
                                    <div className="bg-blue-50 p-6 rounded-xl border border-blue-100">
                                        <h3 className="text-lg font-bold text-blue-800 mb-4 flex items-center gap-2"><Icon name="cloud" /> Sinkronisasi Cloud (Google Sheets)</h3>
                                        <p className="text-sm text-blue-600 mb-4">Masukkan URL Web App Google Script untuk mengaktifkan penyimpanan online.</p>
                                        <Input label="Google Script URL" value={config.googleSheetUrl || ''} onChange={(e) => handleConfigChange({ ...config, googleSheetUrl: e.target.value })} placeholder="https://script.google.com/macros/s/.../exec" />
                                    </div>
                                    <SetupForm config={config} setConfig={handleConfigChange} />
                                </div>
                            )}

                            {activeTab === 'in' && <TransactionForm type="in" onSubmit={handleAddTransaction} onUpdate={handleUpdateTransaction} history={transactions.filter(t => t.type === 'in')} onDelete={handleDelete} onPrint={handlePrint} existingItems={uniqueItems} stockData={inventoryReport} initialData={activeTab === 'in' && transactionToEdit && transactionToEdit.type === 'in' ? transactionToEdit : null} />}
                            {activeTab === 'out' && <TransactionForm type="out" onSubmit={handleAddTransaction} onUpdate={handleUpdateTransaction} history={transactions.filter(t => t.type === 'out')} onDelete={handleDelete} onPrint={handlePrint} existingItems={availableItemsForOutput} stockData={inventoryReport} initialData={activeTab === 'out' && transactionToEdit && transactionToEdit.type === 'out' ? transactionToEdit : null} />}
                            {activeTab === 'preview' && printData && <div className="w-full"><PreviewMode data={printData} config={config} onBack={() => setActiveTab(previousTab)} /></div>}
                            {activeTab === 'report' && (
                                <div className="space-y-6 animate-fade-in">
                                    <div className="flex justify-between items-center bg-white p-2 rounded-xl shadow-sm border border-slate-200">
                                        <div className="flex gap-2">
                                            <button onClick={() => setReportSubTab('stock')} className={`px-4 py-2 rounded-lg text-sm font-bold transition btn-3d ${reportSubTab === 'stock' ? 'bg-slate-800 border-slate-900 text-white' : 'bg-white border-slate-300 text-slate-600 hover:bg-slate-50'}`}>Stok Barang</button>
                                            <button onClick={() => setReportSubTab('history')} className={`px-4 py-2 rounded-lg text-sm font-bold transition btn-3d ${reportSubTab === 'history' ? 'bg-slate-800 border-slate-900 text-white' : 'bg-white border-slate-300 text-slate-600 hover:bg-slate-50'}`}>Riwayat Transaksi</button>
                                        </div>
                                        <button onClick={exportToCSV} className="flex items-center gap-2 btn-3d bg-emerald-500 border-emerald-700 text-white px-4 py-2 rounded-lg shadow hover:bg-emerald-400 transition text-xs md:text-sm font-bold"><Icon name="download" size={16}/> <span className="hidden md:inline">Download Excel</span></button>
                                    </div>

                                    {reportSubTab === 'stock' ? (
                                        <div className="bg-white rounded-xl shadow-sm border border-slate-200 overflow-hidden">
                                            <div className="p-4 border-b border-slate-200 bg-slate-50"><h3 className="font-bold text-slate-700">Tabel Stok Barang</h3></div>
                                            <div className="overflow-x-auto">
                                                <table className="w-full text-sm text-left text-slate-600">
                                                    <thead className="text-xs text-slate-500 uppercase bg-slate-100"><tr><th className="px-6 py-3 min-w-[200px]">Nama Barang</th><th className="px-6 py-3">Foto</th><th className="px-6 py-3">Satuan</th><th className="px-6 py-3 text-center text-blue-600 whitespace-nowrap">Total Masuk</th><th className="px-6 py-3 text-center text-red-600 whitespace-nowrap">Total Keluar</th><th className="px-6 py-3 text-center font-bold text-slate-800 bg-yellow-50 whitespace-nowrap">Stok Saat Ini</th></tr></thead>
                                                    <tbody>
                                                        {inventoryReport.length === 0 ? <tr><td colSpan="6" className="px-6 py-12 text-center text-slate-400">Belum ada data transaksi.</td></tr> : inventoryReport.map((item, idx) => (
                                                            <tr key={idx} className="bg-white border-b border-slate-100 hover:bg-slate-50 transition"><td className="px-6 py-4 font-medium text-slate-900">{item.name}</td><td className="px-6 py-4">{item.image ? <img src={item.image} alt="stok" className="w-10 h-10 object-cover rounded border" /> : <span className="text-xs text-slate-300">-</span>}</td><td className="px-6 py-4">{item.unit}</td><td className="px-6 py-4 text-center">{item.in}</td><td className="px-6 py-4 text-center">{item.out}</td><td className={`px-6 py-4 text-center font-bold ${item.current <= 5 ? 'text-red-600 bg-red-50' : 'text-slate-800 bg-yellow-50'}`}>{item.current}</td></tr>
                                                        ))}
                                                    </tbody>
                                                </table>
                                            </div>
                                        </div>
                                    ) : (
                                        <div className="bg-white rounded-xl shadow-sm border border-slate-200 overflow-hidden">
                                            <div className="p-4 border-b border-slate-200 bg-slate-50 flex justify-between items-center gap-4">
                                                <h3 className="font-bold text-slate-700">Laporan Periodik</h3>
                                                <div className="flex items-center gap-2 bg-slate-100 p-1 rounded-lg">
                                                    <select className="bg-white border border-slate-300 rounded-md px-3 py-1.5 text-xs font-semibold outline-none" value={filterType} onChange={(e) => setFilterType(e.target.value)}>
                                                        <option value="all">Semua Tipe</option>
                                                        <option value="masuk">Barang Masuk</option>
                                                        <option value="keluar">Barang Keluar</option>
                                                    </select>
                                                    <select className="bg-white border border-slate-300 rounded-md px-3 py-1.5 text-xs font-semibold outline-none" value={periodFilter} onChange={(e) => setPeriodFilter(e.target.value)}>
                                                        <option value="daily">Hari Ini</option>
                                                        <option value="weekly">Minggu Ini</option>
                                                        <option value="monthly">Bulan Ini</option>
                                                        <option value="all">Semua Waktu</option>
                                                    </select>
                                                    <button onClick={() => handlePrintReport(filteredHistory)} className="bg-blue-600 hover:bg-blue-700 text-white px-3 py-1.5 rounded-md text-xs font-bold shadow-sm flex items-center gap-1 transition">
                                                        <Icon name="printer" size={14}/> Cetak Laporan
                                                    </button>
                                                </div>
                                            </div>
                                            <div className="overflow-x-auto">
                                                <table className="w-full text-sm text-left text-slate-600">
                                                    <thead className="text-xs text-slate-400 uppercase bg-white border-b border-slate-100">
                                                        <tr>
                                                            <th className="px-4 py-3 whitespace-nowrap">No.Bukti</th><th className="px-4 py-3">Tgl</th><th className="px-4 py-3">Tipe</th><th className="px-4 py-3">Pihak Terkait</th><th className="px-4 py-3">Detail Barang</th><th className="px-4 py-3 text-right">Cetak</th>
                                                        </tr>
                                                    </thead>
                                                    <tbody>
                                                        {filteredHistory.length === 0 ? <tr><td colSpan="6" className="px-4 py-8 text-center text-slate-400">Tidak ada data untuk periode ini.</td></tr> : filteredHistory.map((tx) => (
                                                            <tr key={tx.id} className={`border-b border-slate-50 hover:bg-slate-50 transition ${transactionToEdit && transactionToEdit.id === tx.id ? 'bg-yellow-50' : ''}`}>
                                                                <td className="px-4 py-3 font-mono text-xs">{tx.nomorBukti ? tx.nomorBukti.split('/')[0] : '-'}..</td>
                                                                <td className="px-4 py-3 whitespace-nowrap">{tx.tanggal}</td>
                                                                <td className="px-4 py-3"><span className={`px-2 py-1 rounded text-[10px] font-bold ${tx.type === 'in' ? 'bg-green-100 text-green-700' : 'bg-red-100 text-red-700'}`}>{tx.type === 'in' ? 'MASUK' : 'KELUAR'}</span></td>
                                                                <td className="px-4 py-3">{tx.type === 'in' ? tx.rekanan : tx.unitKerja}</td>
                                                                <td className="px-4 py-3 font-medium text-slate-700">
                                                                    {tx.items && tx.items.length > 1 ? <span className="italic">{tx.items.length} Item ({tx.items[0].namaBarang}...)</span> : (tx.items ? tx.items[0].namaBarang : tx.namaBarang)}
                                                                </td>
                                                                <td className="px-4 py-3 text-right space-x-1 whitespace-nowrap">
                                                                    {deleteConfirmId === tx.id ? (
                                                                        <div className="flex gap-1 justify-end"><button onClick={() => { handleDelete(tx.id); }} className="bg-red-600 text-white px-2 py-1 rounded text-[10px] font-bold hover:bg-red-700 transition">Ya</button><button onClick={() => setDeleteConfirmId(null)} className="bg-gray-300 text-slate-700 px-2 py-1 rounded text-[10px] hover:bg-gray-400 transition">Batal</button></div>
                                                                    ) : (
                                                                        <>
                                                                            <button onClick={() => handlePrint(tx)} className="p-2 rounded-lg bg-blue-50 text-blue-600 hover:bg-blue-100 border border-blue-200 transition shadow-sm btn-3d border-b-2 active:border-b-0 active:mt-[2px]" title="Print"><Icon name="printer" size={14} /></button>
                                                                            <button onClick={() => handleEditClickApp(tx)} className="p-2 rounded-lg bg-yellow-50 text-yellow-600 hover:bg-yellow-100 border border-yellow-200 transition shadow-sm btn-3d border-b-2 active:border-b-0 active:mt-[2px]" title="Edit"><Icon name="edit" size={14} /></button>
                                                                            <button onClick={() => setDeleteConfirmId(tx.id)} className="p-2 rounded-lg bg-red-50 text-red-600 hover:bg-red-100 border border-red-200 transition shadow-sm btn-3d border-b-2 active:border-b-0 active:mt-[2px]" title="Hapus"><Icon name="trash" size={14} /></button>
                                                                        </>
                                                                    )}
                                                                </td>
                                                            </tr>
                                                        ))}
                                                    </tbody>
                                                </table>
                                            </div>
                                        </div>
                                    )}
                                </div>
                            )}
                        </div>
                    </main>
                </div>
            </div>
        );
    };

    const root = ReactDOM.createRoot(document.getElementById('root'));
    root.render(<App />);
    </script>
</body>
</html>