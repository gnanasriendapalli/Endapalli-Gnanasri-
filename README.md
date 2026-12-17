<svg width="1200" height="400" xmlns="http://www.w3.org/2000/svg">
  <defs>
    <linearGradient id="bg" x1="0" y1="0" x2="1" y2="1">
      <stop offset="0%" stop-color="#0A0F2E"/>
      <stop offset="50%" stop-color="#1A0B3D"/>
      <stop offset="100%" stop-color="#2D1B69"/>
    </linearGradient>
    <linearGradient id="line" x1="0" y1="0" x2="1" y2="0">
      <stop offset="0%" stop-color="#8B5CF6"/>
      <stop offset="50%" stop-color="#3B82F6"/>
      <stop offset="100%" stop-color="#06B6D4"/>
    </linearGradient>
    <filter id="glow">
      <feGaussianBlur stdDeviation="4" result="coloredBlur"/>
      <feMerge>
        <feMergeNode in="coloredBlur"/>
        <feMergeNode in="SourceGraphic"/>
      </feMerge>
    </filter>
  </defs>

  <!-- Background -->
  <rect width="1200" height="400" fill="url(#bg)"/>
  
  <!-- Faint Code Left Side -->
  <text x="30" y="50" font-family="monospace" font-size="14" fill="#3B82F6" opacity="0.35">import tensorflow as tf</text>
  <text x="30" y="75" font-family="monospace" font-size="14" fill="#8B5CF6" opacity="0.35">model = Sequential()</text>
  <text x="30" y="100" font-family="monospace" font-size="14" fill="#06B6D4" opacity="0.35">model.add(Dense(128))</text>
  <text x="30" y="330" font-family="monospace" font-size="14" fill="#3B82F6" opacity="0.35">def train_ai():</text>
  <text x="30" y="355" font-family="monospace" font-size="14" fill="#8B5CF6" opacity="0.35">    return "Hello AI"</text>

  <!-- Neural Network Right Side -->
  <g stroke="#8B5CF6" stroke-width="1" opacity="0.6">
    <line x1="850" y1="80" x2="950" y2="120"/>
    <line x1="950" y1="120" x2="1050" y2="90"/>
    <line x1="950" y1="120" x2="980" y2="200"/>
    <line x1="850" y1="180" x2="950" y2="120"/>
    <line x1="850" y1="180" x2="980" y2="200"/>
    <line x1="980" y1="200" x2="1050" y2="250"/>
    <line x1="980" y1="200" x2="880" y2="280"/>
    <line x1="1050" y1="90" x2="1080" y2="180"/>
  </g>
  <g fill="#A78BFA" filter="url(#glow)">
    <circle cx="850" cy="80" r="10"/>
    <circle cx="950" cy="120" r="14"/>
    <circle cx="1050" cy="90" r="9"/>
    <circle cx="850" cy="180" r="8"/>
    <circle cx="980" cy="200" r="16"/>
    <circle cx="1050" cy="250" r="10"/>
    <circle cx="880" cy="280" r="9"/>
    <circle cx="1080" cy="180" r="8"/>
  </g>

  <!-- Center Text -->
  <text x="600" y="165" font-family="Arial, sans-serif" font-size="52" font-weight="bold" fill="white" text-anchor="middle">Endapalli Gnanasri</text>
  
  <!-- Glowing Line -->
  <rect x="400" y="195" width="400" height="4" rx="2" fill="url(#line)"/>

  <text x="600" y="235" font-family="Arial, sans-serif" font-size="22" fill="#E9D5FF" text-anchor="middle">B.Tech AIML | Aspiring AI Engineer</text>

  <!-- Pill Bar -->
  <rect x="300" y="265" width="600" height="42" rx="21" fill="#1E1B4B" stroke="#8B5CF6" stroke-width="1"/>
  <text x="600" y="292" font-family="Arial, sans-serif" font-size="17" fill="white" text-anchor="middle">🧠 Machine Learning  |  🤖 AI  |  🐍 Python  |  🔬 Deep Learning</text>
</svg>
