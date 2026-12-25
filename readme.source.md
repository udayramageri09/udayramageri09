```aura width=860 height=230
<div style={{
  width: '100%', height: '100%', background: '#0D1117',
  display: 'flex', flexDirection: 'column', justifyContent: 'center',
  padding: '0 56px', fontFamily: 'Inter', position: 'relative',
  overflow: 'hidden', borderRadius: 14, border: '1px solid #21262D'
}}>
  <style>{`
    @keyframes drift { 0%,100% { transform: translateX(0px); opacity: 0.55; } 50% { transform: translateX(-90px); opacity: 0.85; } }
    #glow { animation: drift 14s ease-in-out infinite; }
  `}</style>
  <svg width="860" height="230" style={{ position: 'absolute', top: 0, left: 0 }}>
    <defs>
      <radialGradient id="g" cx="50%" cy="50%" r="50%">
        <stop offset="0%" stopColor="rgba(47,129,247,0.35)" />
        <stop offset="70%" stopColor="rgba(47,129,247,0)" />
      </radialGradient>
    </defs>
    <circle id="glow" cx="700" cy="60" r="220" fill="url(#g)" />
  </svg>
  <div style={{ display: 'flex', fontSize: 13, letterSpacing: 3, color: '#7D8590', textTransform: 'uppercase' }}>Backend · Full-stack · Product Engineering</div>
  <div style={{ display: 'flex', fontSize: 46, fontWeight: 700, color: '#F0F6FC', marginTop: 10 }}>Uday Ramageri</div>
  <div style={{ display: 'flex', fontSize: 17, color: '#9198A1', marginTop: 10 }}>B.E. Information Science and Engineering · BMS College of Engineering, Bangalore · 2027</div>
  <div style={{ display: 'flex', marginTop: 22 }}>
    <div style={{ display: 'flex', padding: '6px 14px', background: '#161B22', border: '1px solid #3D444D', borderRadius: 999, color: '#C9D1D9', fontSize: 14, marginRight: 10 }}>CGPA 8.7</div>
    <div style={{ display: 'flex', padding: '6px 14px', background: '#161B22', border: '1px solid #3D444D', borderRadius: 999, color: '#C9D1D9', fontSize: 14, marginRight: 10 }}>TCS Prime · Top 3%</div>
    <div style={{ display: 'flex', padding: '6px 14px', background: '#161B22', border: '1px solid #3D444D', borderRadius: 999, color: '#C9D1D9', fontSize: 14 }}>Infosys DSE · Top 1%</div>
  </div>
</div>
```

<p align="center">
  <a href="https://www.linkedin.com/in/udayramageri09/">LinkedIn</a> ·
  <a href="https://leetcode.com/u/uday_ramageri09/">LeetCode</a> ·
  <a href="mailto:udayramageriofficial09@gmail.com">udayramageriofficial09@gmail.com</a>
</p>

I build backend services and full-stack products end to end: APIs, data models, dashboards, tests and CI, with documentation that explains how they work.

## At a glance

| Highlight | Detail |
|---|---|
| **CGPA 8.7 / 10** | B.E. Information Science and Engineering, BMSCE (2023–2027) |
| **TCS NQT 2026** | Selected for the TCS Prime role, top 3% of 900+ BMSCE candidates |
| **Infosys HackWithInfy 2026** | Selected for the DSE role, top 1% of 700+ BMSCE candidates |
| **IEEE Bangalore Section Scholarship 2026** | One of 50 recipients across 125+ student branches |
| **Web Development Lead, BMSCE IEEE** | Led the [branch portal](https://www.bmsceieee.com/): 200+ new members and 150+ IEEEXtreme registrations, cutting registration time by 80% and 90% |

## Projects

```aura width=420 height=190 inline link="https://github.com/udayramageri09/spidr"
<div style={{ width: '100%', height: '100%', display: 'flex', flexDirection: 'column', padding: 24, background: '#0D1117', border: '1px solid #21262D', borderRadius: 12, fontFamily: 'Inter' }}>
  <div style={{ display: 'flex', justifyContent: 'space-between', alignItems: 'center' }}>
    <div style={{ display: 'flex', fontSize: 22, fontWeight: 700, color: '#F0F6FC' }}>SPIDR</div>
    <div style={{ display: 'flex', fontSize: 12, color: '#3FB950', border: '1px solid #238636', borderRadius: 999, padding: '3px 10px' }}>Completed</div>
  </div>
  <div style={{ display: 'flex', fontSize: 14, color: '#9198A1', marginTop: 12, lineHeight: 1.5 }}>Service dependency mapping with reverse-BFS blast-radius analysis, incident root-cause ranking and a health dashboard.</div>
  <div style={{ display: 'flex', fontSize: 12, color: '#7D8590', marginTop: 'auto' }}>TypeScript · React · Express · MySQL · Docker</div>
</div>
```
```aura width=420 height=190 inline link="https://github.com/udayramageri09/fin-sphere-major-project"
<div style={{ width: '100%', height: '100%', display: 'flex', flexDirection: 'column', padding: 24, background: '#0D1117', border: '1px solid #21262D', borderRadius: 12, fontFamily: 'Inter' }}>
  <div style={{ display: 'flex', justifyContent: 'space-between', alignItems: 'center' }}>
    <div style={{ display: 'flex', fontSize: 22, fontWeight: 700, color: '#F0F6FC' }}>FinSphere</div>
    <div style={{ display: 'flex', fontSize: 12, color: '#3FB950', border: '1px solid #238636', borderRadius: 999, padding: '3px 10px' }}>Completed</div>
  </div>
  <div style={{ display: 'flex', fontSize: 14, color: '#9198A1', marginTop: 12, lineHeight: 1.5 }}>Student finance app with OCR statement import, regression forecasts and anomaly detection from a Python service.</div>
  <div style={{ display: 'flex', fontSize: 12, color: '#7D8590', marginTop: 'auto' }}>React · Express · PostgreSQL · FastAPI</div>
</div>
```

```aura width=420 height=190 inline link="https://github.com/udayramageri09/bitecampus"
<div style={{ width: '100%', height: '100%', display: 'flex', flexDirection: 'column', padding: 24, background: '#0D1117', border: '1px solid #21262D', borderRadius: 12, fontFamily: 'Inter' }}>
  <div style={{ display: 'flex', justifyContent: 'space-between', alignItems: 'center' }}>
    <div style={{ display: 'flex', fontSize: 22, fontWeight: 700, color: '#F0F6FC' }}>BiteCampus</div>
    <div style={{ display: 'flex', fontSize: 12, color: '#D29922', border: '1px solid #9E6A03', borderRadius: 999, padding: '3px 10px' }}>In progress</div>
  </div>
  <div style={{ display: 'flex', fontSize: 14, color: '#9198A1', marginTop: 12, lineHeight: 1.5 }}>Hostel-mess platform for a planned BMSCE pilot. Google sign-in, sessions, roles and audit log built; QR meal redemption next.</div>
  <div style={{ display: 'flex', fontSize: 12, color: '#7D8590', marginTop: 'auto' }}>TypeScript · React · Express · PostgreSQL</div>
</div>
```
```aura width=420 height=190 inline link="https://github.com/udayramageri09/vitals"
<div style={{ width: '100%', height: '100%', display: 'flex', flexDirection: 'column', padding: 24, background: '#0D1117', border: '1px solid #21262D', borderRadius: 12, fontFamily: 'Inter' }}>
  <div style={{ display: 'flex', justifyContent: 'space-between', alignItems: 'center' }}>
    <div style={{ display: 'flex', fontSize: 22, fontWeight: 700, color: '#F0F6FC' }}>Vitals</div>
    <div style={{ display: 'flex', fontSize: 12, color: '#D29922', border: '1px solid #9E6A03', borderRadius: 999, padding: '3px 10px' }}>Building</div>
  </div>
  <div style={{ display: 'flex', fontSize: 14, color: '#9198A1', marginTop: 12, lineHeight: 1.5 }}>Uptime monitor designed to time DNS, TCP, TLS and HTTP separately, with workers sharing checks through PostgreSQL row leases.</div>
  <div style={{ display: 'flex', fontSize: 12, color: '#7D8590', marginTop: 'auto' }}>TypeScript · Node.js · PostgreSQL · Redis</div>
</div>
```

```aura width=420 height=190 inline link="https://github.com/udayramageri09/claimguard"
<div style={{ width: '100%', height: '100%', display: 'flex', flexDirection: 'column', padding: 24, background: '#0D1117', border: '1px solid #21262D', borderRadius: 12, fontFamily: 'Inter' }}>
  <div style={{ display: 'flex', justifyContent: 'space-between', alignItems: 'center' }}>
    <div style={{ display: 'flex', fontSize: 22, fontWeight: 700, color: '#F0F6FC' }}>ClaimGuard</div>
    <div style={{ display: 'flex', fontSize: 12, color: '#D29922', border: '1px solid #9E6A03', borderRadius: 999, padding: '3px 10px' }}>Building</div>
  </div>
  <div style={{ display: 'flex', fontSize: 14, color: '#9198A1', marginTop: 12, lineHeight: 1.5 }}>Service designed to score synthetic healthcare claims for denial risk before billing and route risky ones to human review.</div>
  <div style={{ display: 'flex', fontSize: 12, color: '#7D8590', marginTop: 'auto' }}>TypeScript · Express · PostgreSQL · Redis</div>
</div>
```
```aura width=420 height=190 inline link="https://github.com/udayramageri09/hire-sync"
<div style={{ width: '100%', height: '100%', display: 'flex', flexDirection: 'column', padding: 24, background: '#0D1117', border: '1px solid #21262D', borderRadius: 12, fontFamily: 'Inter' }}>
  <div style={{ display: 'flex', justifyContent: 'space-between', alignItems: 'center' }}>
    <div style={{ display: 'flex', fontSize: 22, fontWeight: 700, color: '#F0F6FC' }}>HireSync</div>
    <div style={{ display: 'flex', fontSize: 12, color: '#8B949E', border: '1px solid #30363D', borderRadius: 999, padding: '3px 10px' }}>Prototype</div>
  </div>
  <div style={{ display: 'flex', fontSize: 14, color: '#9198A1', marginTop: 12, lineHeight: 1.5 }}>Campus placement tracker with a job feed, tier filters and an applications page; backend and database next.</div>
  <div style={{ display: 'flex', fontSize: 12, color: '#7D8590', marginTop: 'auto' }}>HTML · CSS · JavaScript</div>
</div>
```

## Tech stack

**Languages:** TypeScript, JavaScript, C++, Python, SQL<br>
**Backend:** Node.js, Express, REST APIs, FastAPI, authentication and authorization<br>
**Frontend:** React, Next.js, Tailwind CSS<br>
**Data:** PostgreSQL, MySQL, Redis, Prisma<br>
**Testing and DevOps:** Vitest, Playwright, pytest, Docker, GitHub Actions

## Leadership

- **Placement Coordinator**, ISE 2027 batch at BMSCE, elected by my class
- **Vice Chairperson**, BMSCE IEEE Student Branch (2025)
- **Bangalore Section Co-Lead**, IEEEXtreme 19.0

<sub>Also built: <a href="https://github.com/udayramageri09/minisoc">MiniSoC</a> and <a href="https://github.com/udayramageri09/cloud-pulse">CloudPulse</a>, systems projects in C++ and Python.</sub>

<p align="center"><sub>Open to SDE internships and 2027 new-grad software engineering roles.</sub></p>
