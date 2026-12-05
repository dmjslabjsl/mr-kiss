<script lang="ts">
  import { BLUSH_TONES, HAIR_COLORS, HAIR_STYLES, SKINS } from '../looks';
  import type { Look } from '../types';

  interface Props {
    look: Look;
    /** Optional base blush (0–1). Scenes usually drive --blush from a wrapper. */
    blush?: number;
    pout?: boolean;
    eyesClosed?: boolean;
    animate?: boolean;
    class?: string;
  }

  let { look, blush, pout = false, eyesClosed = false, animate = true, class: className = '' }: Props =
    $props();

  let uid = $state('');
  // A stable, collision-free prefix for SVG gradient ids.
  let idCounter = 0;
  {
    uid = `av${++idCounter}-${Math.random().toString(36).slice(2, 7)}`;
  }

  let skin = $derived(SKINS[look.skin] ?? SKINS[0]!);
  let hair = $derived(HAIR_COLORS[look.hairColor] ?? HAIR_COLORS[0]!);
  let tone = $derived(BLUSH_TONES[look.blush] ?? BLUSH_TONES[0]!);
  // An unknown style index falls back to the first style rather than leaving
  // the avatar with only the common hair cap.
  let hairIndex = $derived(
    Number.isInteger(look.hair) && look.hair >= 0 && look.hair < HAIR_STYLES.length
      ? look.hair
      : 0
  );

  // Every silhouette shares the crown, temples, hairline, and ear line.
  // Only the jaw and chin change, which keeps all hair layers anchored.
  const FACE_PATHS = [
    // Round
    'M120 30 C165 30 193 60 196 108 C197 120 196 131 194 138 C192 164 184 185 168 198 C154 209 138 214 120 214 C102 214 86 209 72 198 C56 185 48 164 46 138 C46 131 44 120 44 108 C47 60 75 30 120 30 Z',
    // Oval
    'M120 30 C165 30 193 60 196 108 C197 120 196 131 194 138 C188 160 179 188 164 204 C152 216 137 220 120 220 C103 220 88 216 76 204 C61 188 52 160 46 138 C46 131 44 120 44 108 C47 60 75 30 120 30 Z',
    // Square
    'M120 30 C165 30 193 60 196 108 C197 120 196 131 194 138 C198 162 200 190 192 201 C181 213 157 217 120 217 C83 217 59 213 48 201 C40 190 42 162 46 138 C46 131 44 120 44 108 C47 60 75 30 120 30 Z',
    // Heart
    'M120 30 C165 30 193 60 196 108 C197 120 196 131 194 138 C199 158 193 183 172 199 C156 212 139 220 120 224 C101 220 84 212 68 199 C47 183 41 158 46 138 C46 131 44 120 44 108 C47 60 75 30 120 30 Z',
    // Long
    'M120 30 C165 30 193 60 196 108 C197 120 196 131 194 138 C186 162 177 194 164 210 C152 222 138 226 120 226 C102 226 88 222 76 210 C63 194 54 162 46 138 C46 131 44 120 44 108 C47 60 75 30 120 30 Z',
  ];
  let facePath = $derived(FACE_PATHS[look.face] ?? FACE_PATHS[0]!);
  // Side hair follows the jaw width. The shared crown stays fixed; the
  // style overlays and back silhouette fan out for square faces and draw in
  // for oval/long faces so no hairstyle floats away from the head.
  const HAIR_SPREAD = [1, 0.978, 1.06, 1.025, 0.95];
  let hairFitTransform = $derived(
    `translate(120 130) scale(${HAIR_SPREAD[look.face] ?? 1} 1) translate(-120 -130)`
  );

  let blinking = $state(false);

  $effect(() => {
    if (!animate) return;
    if (typeof window === 'undefined') return;
    if (window.matchMedia('(prefers-reduced-motion: reduce)').matches) return;

    let openTimer: ReturnType<typeof setTimeout> | undefined;
    let closeTimer: ReturnType<typeof setTimeout> | undefined;
    let stopped = false;

    const blink = () => {
      if (stopped) return;
      blinking = true;
      closeTimer = setTimeout(() => {
        blinking = false;
        openTimer = setTimeout(blink, 2800 + Math.random() * 3600);
      }, 120 + Math.random() * 70);
    };

    openTimer = setTimeout(blink, 1400 + Math.random() * 2600);

    return () => {
      stopped = true;
      clearTimeout(openTimer);
      clearTimeout(closeTimer);
    };
  });

  let blushStyle = $derived(blush == null ? '' : `--blush:${blush}`);
</script>

<div
  class="avatar-shell {className}"
  class:pout
  class:animate
  style={blushStyle}
  aria-hidden="true"
>
  <svg viewBox="0 0 240 260" class="avatar-svg" xmlns="http://www.w3.org/2000/svg">
    <defs>
      <linearGradient id="skin-{uid}" x1="0.25" y1="0" x2="0.7" y2="1">
        <stop offset="0" stop-color={skin.highlight} />
        <stop offset="0.45" stop-color={skin.base} />
        <stop offset="1" stop-color={skin.shade} />
      </linearGradient>
      <linearGradient id="neck-{uid}" x1="0" y1="0" x2="0" y2="1">
        <stop offset="0" stop-color={skin.shade} />
        <stop offset="1" stop-color={skin.base} />
      </linearGradient>
      <linearGradient id="hair-{uid}" x1="0.25" y1="0" x2="0.7" y2="1">
        <stop offset="0" stop-color={hair.base} />
        <stop offset="0.55" stop-color={hair.base} />
        <stop offset="1" stop-color={hair.dark} />
      </linearGradient>
      <linearGradient id="hairback-{uid}" x1="0" y1="0" x2="0.5" y2="1">
        <stop offset="0" stop-color={hair.base} />
        <stop offset="1" stop-color={hair.dark} />
      </linearGradient>
      <linearGradient id="sweater-{uid}" x1="0.2" y1="0" x2="0.75" y2="1">
        <stop offset="0" stop-color={tone.sweater} />
        <stop offset="1" stop-color={tone.trim} />
      </linearGradient>
      <radialGradient id="cheek-{uid}" cx="0.5" cy="0.5" r="0.5">
        <stop offset="0" stop-color={tone.cheek} stop-opacity="0.9" />
        <stop offset="0.55" stop-color={tone.cheek} stop-opacity="0.44" />
        <stop offset="1" stop-color={tone.cheek} stop-opacity="0" />
      </radialGradient>
      <radialGradient id="iris-{uid}" cx="0.42" cy="0.36" r="0.7">
        <stop offset="0" stop-color="#684741" />
        <stop offset="0.55" stop-color="#44302d" />
        <stop offset="1" stop-color="#2a1c1b" />
      </radialGradient>
      <clipPath id="face-{uid}">
        <path d={facePath} />
      </clipPath>
    </defs>

    <ellipse cx="120" cy="252" rx="78" ry="11" fill="#7d4a45" opacity="0.11" />

    <g class="breathe">
      <!-- Shoulders & sweater -->
      <g class="body">
        <path
          d="M120 208 C104 208 93 216 82 226 C68 238 58 250 54 262 L186 262 C182 250 172 238 158 226 C147 216 136 208 120 208 Z"
          fill="url(#sweater-{uid})"
        />
        <path
          d="M97 216 C103 228 137 228 143 216"
          fill="none"
          stroke={tone.trim}
          stroke-width="5"
          stroke-linecap="round"
        />
        <path d="M96 223 C109 240 131 240 144 223" fill="none" stroke="#fff8f0" stroke-width="1.5" opacity="0.35" />
        <g opacity="0.75">
          <path
            d="M120 249 C114 243 108 247 109 253 C110 259 120 262 120 262 C120 262 130 259 131 253 C132 247 126 243 120 249 Z"
            fill={tone.trim}
          />
        </g>
        <path d="M66 250 C70 256 68 260 64 262" stroke={tone.trim} stroke-width="1.5" fill="none" opacity="0.5" />
        <path d="M174 250 C170 256 172 260 176 262" stroke={tone.trim} stroke-width="1.5" fill="none" opacity="0.5" />
      </g>

      <g class="head-sway">
        <!-- Hair, behind -->
        <g class="hair-back" transform={hairFitTransform}>
          {#if hairIndex === 0}
            <path
              d="M44 122 C36 74 60 34 104 27 C150 20 192 43 198 88 C201 105 198 121 192 132 C190 111 182 94 170 84 C157 92 143 92 133 82 C119 94 99 96 85 84 C70 92 58 104 54 124 C52 135 46 134 44 122 Z"
              fill="url(#hairback-{uid})"
            />
          {:else if hairIndex === 1}
            <path
              d="M46 112 C39 67 63 33 106 27 C153 20 197 43 202 88 C207 117 203 157 196 186 C194 197 183 199 178 190 C184 164 186 142 180 120 C174 100 164 86 150 78 C130 98 103 104 79 92 C65 86 56 96 52 118 C48 144 52 168 58 189 C61 199 50 201 47 191 C40 167 38 140 46 112 Z"
              fill="url(#hairback-{uid})"
            />
          {:else if hairIndex === 2}
            <path
              d="M50 108 C41 63 67 29 112 25 C159 21 198 45 202 92 C205 113 199 133 204 157 C209 183 203 207 207 229 C209 243 200 253 191 258 L168 258 C176 233 172 213 168 193 C163 171 168 149 163 129 C159 107 150 94 141 86 C121 102 95 106 73 93 C63 103 55 121 55 147 C55 177 62 205 58 227 C56 242 62 252 71 258 L43 258 C33 252 29 242 32 228 C36 203 33 179 38 155 C42 131 46 120 50 108 Z"
              fill="url(#hairback-{uid})"
            />
          {:else if hairIndex === 3}
            <circle cx="120" cy="22" r="25" fill="url(#hairback-{uid})" />
            <path d="M100 26 C108 14 132 14 140 26" stroke={hair.light} stroke-width="3" fill="none" stroke-linecap="round" opacity="0.5" />
            <path d="M102 38 C112 31 128 31 138 38" stroke={hair.dark} stroke-width="4" fill="none" stroke-linecap="round" opacity="0.65" />
            <path
              d="M49 112 C43 71 64 35 104 29 C151 23 195 44 198 89 C201 103 197 117 191 127 C189 106 181 92 169 82 C152 92 136 92 124 83 C107 94 87 94 73 82 C61 92 54 106 52 124 C50 133 46 127 49 112 Z"
              fill="url(#hairback-{uid})"
            />
          {:else if hairIndex === 4}
            <g fill="url(#hairback-{uid})">
              <circle cx="58" cy="86" r="27" />
              <circle cx="82" cy="50" r="26" />
              <circle cx="121" cy="33" r="27" />
              <circle cx="161" cy="48" r="26" />
              <circle cx="191" cy="83" r="26" />
              <circle cx="55" cy="124" r="23" />
              <circle cx="193" cy="123" r="23" />
              <circle cx="64" cy="154" r="19" />
              <circle cx="185" cy="152" r="18" />
            </g>
            <g fill="none" stroke={hair.light} stroke-width="2.5" stroke-linecap="round" opacity="0.32">
              <path d="M47 78 C55 68 65 66 73 70" />
              <path d="M79 36 C89 28 102 27 111 32" />
              <path d="M153 35 C165 32 176 38 181 48" />
              <path d="M184 110 C190 118 191 128 187 136" />
            </g>
          {:else if hairIndex === 5}
            <path
              d="M48 110 C41 67 68 33 110 27 C157 21 197 46 200 92 C202 112 195 128 200 146 C206 170 194 186 200 206 C206 226 192 243 200 258 L175 258 C184 238 174 220 180 198 C186 178 178 160 184 140 C190 118 180 94 162 82 C139 100 112 106 84 93 C67 103 58 123 58 147 C58 173 66 192 60 211 C56 227 64 244 56 258 L34 258 C24 238 34 216 30 194 C26 168 36 142 40 122 C42 116 44 112 48 110 Z"
              fill="url(#hairback-{uid})"
            />
            <path d="M54 158 C62 148 58 136 64 126" stroke={hair.light} stroke-width="3" fill="none" opacity="0.3" stroke-linecap="round" />
            <path d="M190 158 C184 146 190 134 186 122" stroke={hair.light} stroke-width="3" fill="none" opacity="0.3" stroke-linecap="round" />
          {:else if hairIndex === 6}
            <path
              d="M49 118 C41 76 65 34 105 28 C151 22 194 44 198 88 C200 102 196 116 190 126 C187 107 179 92 166 82 C151 90 135 92 121 84 C105 92 85 94 69 84 C59 94 53 108 53 128 C51 137 47 132 49 118 Z"
              fill="url(#hairback-{uid})"
            />
            <path d="M51 116 C46 127 46 139 52 150 C56 141 58 129 64 121 Z" fill="url(#hairback-{uid})" />
            <path d="M189 116 C194 127 194 139 188 150 C184 141 182 129 176 121 Z" fill="url(#hairback-{uid})" />
          {:else if hairIndex === 7}
            <path
              d="M49 112 C43 70 66 34 106 28 C152 21 195 44 198 89 C200 104 196 118 190 128 C188 107 180 93 168 83 C151 94 135 94 123 85 C106 96 86 96 72 84 C61 94 54 108 52 126 C50 136 46 130 49 112 Z"
              fill="url(#hairback-{uid})"
            />
            <path d="M52 118 C48 132 50 146 58 156 C61 144 60 132 64 122 Z" fill="url(#hairback-{uid})" />
            <path d="M188 118 C192 132 190 146 182 156 C179 144 180 132 176 122 Z" fill="url(#hairback-{uid})" />
          {:else if hairIndex === 8}
            <circle cx="79" cy="28" r="23" fill="url(#hairback-{uid})" />
            <circle cx="161" cy="28" r="23" fill="url(#hairback-{uid})" />
            <path d="M62 18 C69 9 84 6 94 13" stroke={hair.light} stroke-width="3" fill="none" stroke-linecap="round" opacity="0.45" />
            <path d="M146 13 C156 6 171 9 178 18" stroke={hair.light} stroke-width="3" fill="none" stroke-linecap="round" opacity="0.45" />
            <path
              d="M49 112 C43 70 66 34 106 28 C152 21 195 44 198 89 C200 104 196 118 190 128 C188 107 180 93 168 83 C151 94 135 94 123 85 C106 96 86 96 72 84 C61 94 54 108 52 126 C50 136 46 130 49 112 Z"
              fill="url(#hairback-{uid})"
            />
          {:else if hairIndex === 9}
            <path
              d="M49 112 C43 70 66 34 106 28 C152 21 195 44 198 89 C200 104 196 118 190 128 C188 107 180 93 168 83 C151 94 135 94 123 85 C106 96 86 96 72 84 C61 94 54 108 52 126 C50 136 46 130 49 112 Z"
              fill="url(#hairback-{uid})"
            />
            <path
              d="M172 58 C193 30 222 40 226 70 C229 95 213 112 218 137 C223 161 234 183 226 208 C220 228 204 231 196 216 C188 201 190 181 184 161 C178 141 176 117 172 96 C169 80 169 68 172 58 Z"
              fill="url(#hairback-{uid})"
            />
            <path d="M196 62 C211 68 219 82 220 99" stroke={hair.light} stroke-width="4" fill="none" stroke-linecap="round" opacity="0.38" />
            <path d="M208 118 C213 137 221 157 218 179" stroke={hair.light} stroke-width="3" fill="none" stroke-linecap="round" opacity="0.25" />
          {:else if hairIndex === 10}
            <path
              d="M49 112 C43 70 66 34 106 28 C152 21 195 44 198 89 C200 104 196 118 190 128 C188 107 180 93 168 83 C151 94 135 94 123 85 C106 96 86 96 72 84 C61 94 54 108 52 126 C50 136 46 130 49 112 Z"
              fill="url(#hairback-{uid})"
            />
            <path d="M52 118 C48 132 50 146 58 156 C61 144 60 132 64 122 Z" fill="url(#hairback-{uid})" />
            <path d="M188 118 C192 132 190 146 182 156 C179 144 180 132 176 122 Z" fill="url(#hairback-{uid})" />
          {:else if hairIndex === 11}
            <path
              d="M50 108 C41 63 67 29 112 25 C159 21 198 45 202 92 C205 113 199 133 204 157 C209 183 203 207 207 229 C209 243 200 253 191 258 L168 258 C176 233 172 213 168 193 C163 171 168 149 163 129 C159 107 150 94 141 86 C121 102 95 106 73 93 C63 103 55 121 55 147 C55 177 62 205 58 227 C56 242 62 252 71 258 L43 258 C33 252 29 242 32 228 C36 203 33 179 38 155 C42 131 46 120 50 108 Z"
              fill="url(#hairback-{uid})"
            />
            <circle cx="120" cy="18" r="20" fill="url(#hairback-{uid})" />
            <path d="M104 30 C110 20 130 20 136 30" stroke={hair.light} stroke-width="3" fill="none" stroke-linecap="round" opacity="0.42" />
            <path d="M105 39 C112 33 128 33 135 39" stroke={hair.dark} stroke-width="3" fill="none" stroke-linecap="round" opacity="0.55" />
            <path d="M58 160 C54 184 60 206 58 228" stroke={hair.light} stroke-width="3" fill="none" stroke-linecap="round" opacity="0.28" />
            <path d="M186 160 C190 184 184 206 187 228" stroke={hair.light} stroke-width="3" fill="none" stroke-linecap="round" opacity="0.28" />
          {:else if hairIndex === 12}
            <path
              d="M46 112 C39 68 64 34 106 28 C153 22 196 44 200 88 C204 112 200 146 194 170 C189 188 182 198 175 191 C180 174 184 156 178 138 C172 120 163 105 150 95 C130 110 104 114 80 100 C68 95 58 98 54 116 C50 138 54 162 60 182 C63 193 56 199 50 192 C43 172 40 142 46 112 Z"
              fill="url(#hairback-{uid})"
            />
            <path d="M55 166 C51 181 55 196 63 207 C67 196 65 184 69 174 Z" fill="url(#hairback-{uid})" />
            <path d="M185 166 C189 181 185 196 177 207 C173 196 175 184 171 174 Z" fill="url(#hairback-{uid})" />
            <path d="M68 116 C86 130 104 136 120 135 C138 136 156 128 172 112" stroke={hair.light} stroke-width="3.5" fill="none" stroke-linecap="round" opacity="0.3" />
            <path d="M58 184 C70 196 82 202 94 203" stroke={hair.light} stroke-width="2.5" fill="none" stroke-linecap="round" opacity="0.26" />
          {:else if hairIndex === 13}
            <path
              d="M47 110 C40 66 66 31 109 26 C155 21 197 44 200 90 C202 110 196 130 200 152 C204 176 199 204 202 230 C204 246 195 258 184 258 L156 258 C164 232 161 208 159 186 C157 164 161 144 159 124 C157 106 149 94 141 86 C121 102 95 106 73 93 C63 103 56 121 56 147 C56 175 60 204 58 228 C57 242 64 252 74 258 L44 258 C34 252 32 242 35 228 C39 204 36 180 40 156 C44 132 46 120 47 110 Z"
              fill="url(#hairback-{uid})"
            />
            <path d="M62 156 C58 184 63 211 61 238" stroke={hair.light} stroke-width="3.5" fill="none" stroke-linecap="round" opacity="0.32" />
            <path d="M184 156 C188 184 183 211 185 238" stroke={hair.light} stroke-width="3.5" fill="none" stroke-linecap="round" opacity="0.32" />
          {/if}
        </g>

        <!-- Ears -->
        <g>
          <ellipse cx="46" cy="132" rx="11" ry="17" fill={skin.base} transform="rotate(-8 46 132)" />
          <path d="M44 126 C48 128 48 136 44 140" stroke={skin.shade} stroke-width="2.2" fill="none" stroke-linecap="round" />
          <ellipse cx="194" cy="132" rx="11" ry="17" fill={skin.base} transform="rotate(8 194 132)" />
          <path d="M196 126 C192 128 192 136 196 140" stroke={skin.shade} stroke-width="2.2" fill="none" stroke-linecap="round" />
        </g>

        <!-- Head -->
        <g class="head">
          <path d="M106 186 L106 212 C106 221 112 226 120 226 C128 226 134 221 134 212 L134 186 Z" fill="url(#neck-{uid})" />
          <path d={facePath} fill="url(#skin-{uid})" stroke={skin.shade} stroke-width="1" stroke-opacity="0.2" stroke-linejoin="round" />
          <path
            d="M120 37 C154 37 180 57 188 91 C176 72 154 61 120 61 C86 61 64 72 52 91 C60 57 86 37 120 37 Z"
            fill="#fff8ee"
            opacity="0.13"
            clip-path="url(#face-{uid})"
          />

          <!-- Brows -->
          <g class="brows" stroke={hair.dark} stroke-width="4.4" stroke-linecap="round" fill="none">
            <path class="brow brow-l" d="M75 104 Q88 96 102 101" />
            <path class="brow brow-r" d="M138 101 Q152 96 165 104" />
          </g>

          <!-- Eyes -->
          <g class="eye eye-l" class:closed={blinking || eyesClosed}>
            <ellipse cx="90" cy="126" rx="11.5" ry="13" fill="#fff8f0" />
            <circle cx="90" cy="127" r="8.4" fill="url(#iris-{uid})" />
            <circle cx="90" cy="130" r="3.1" fill="#7a544b" opacity="0.75" />
            <circle cx="86.7" cy="122.4" r="2.7" fill="#fffdf8" opacity="0.95" />
            <circle cx="93.4" cy="131.2" r="1.25" fill="#fffdf8" opacity="0.65" />
            <path d="M79 125 Q90 112.8 101 125" stroke="#3e2b29" stroke-width="2.8" fill="none" stroke-linecap="round" />
            <path d="M77.6 121.5 L74.8 118.8" stroke="#3e2b29" stroke-width="2.2" stroke-linecap="round" />
            <path d="M80.7 117.8 L78.6 114.6" stroke="#3e2b29" stroke-width="1.9" stroke-linecap="round" />
          </g>
          <g class="eye eye-r" class:closed={blinking || eyesClosed}>
            <ellipse cx="150" cy="126" rx="11.5" ry="13" fill="#fff8f0" />
            <circle cx="150" cy="127" r="8.4" fill="url(#iris-{uid})" />
            <circle cx="150" cy="130" r="3.1" fill="#7a544b" opacity="0.75" />
            <circle cx="146.7" cy="122.4" r="2.7" fill="#fffdf8" opacity="0.95" />
            <circle cx="153.4" cy="131.2" r="1.25" fill="#fffdf8" opacity="0.65" />
            <path d="M139 125 Q150 112.8 161 125" stroke="#3e2b29" stroke-width="2.8" fill="none" stroke-linecap="round" />
            <path d="M162.4 121.5 L165.2 118.8" stroke="#3e2b29" stroke-width="2.2" stroke-linecap="round" />
            <path d="M159.3 117.8 L161.4 114.6" stroke="#3e2b29" stroke-width="1.9" stroke-linecap="round" />
          </g>

          <!-- Nose -->
          <path d="M116 143 Q120 148 124 143" stroke={skin.deep} stroke-width="2.4" fill="none" stroke-linecap="round" opacity="0.7" />

          <!-- Blush -->
          <g clip-path="url(#face-{uid})">
            <g class="blush">
              <ellipse cx="76" cy="153" rx="25" ry="14.5" fill="url(#cheek-{uid})" />
              <ellipse cx="164" cy="153" rx="25" ry="14.5" fill="url(#cheek-{uid})" />
            </g>
            <g class="blush-lines" fill="none" stroke={tone.cheek} stroke-width="1.7" stroke-linecap="round">
              <path d="M62 148 L66 154" />
              <path d="M69 146 L73 153" />
              <path d="M76 147 L79 153" />
              <path d="M178 148 L174 154" />
              <path d="M171 146 L167 153" />
              <path d="M164 147 L161 153" />
            </g>
            <g class="freckles" fill={skin.deep}>
              <circle cx="66" cy="160" r="1.1" />
              <circle cx="73" cy="164" r="0.9" />
              <circle cx="61" cy="166" r="0.8" />
              <circle cx="174" cy="160" r="1.1" />
              <circle cx="167" cy="164" r="0.9" />
              <circle cx="179" cy="166" r="0.8" />
            </g>
          </g>

          <!-- Mouth -->
          <g class="mouth-neutral">
            <path d="M107 168 Q113 174 120 171 Q127 174 133 168" fill="none" stroke={tone.lip} stroke-width="3.1" stroke-linecap="round" />
            <path d="M108 170 Q120 181 132 170 Q120 175 108 170 Z" fill={tone.lip} opacity="0.16" />
          </g>
          <g class="mouth-pout">
            <path
              d="M106 163 C109 155 116 155 120 159 C124 155 131 155 134 163 C135 168 129 171 120 171 C111 171 105 168 106 163 Z"
              fill={tone.lip}
            />
            <path
              d="M109 168 C113 165 127 165 131 168 C131 174 127 180 120 180 C113 180 109 174 109 168 Z"
              fill={tone.lip}
            />
            <path d="M110 167 Q120 171 130 167" stroke="#7c3142" stroke-width="1" fill="none" stroke-linecap="round" opacity="0.35" />
            <path d="M112 174 Q118 177 123 175" stroke="#fff7f1" stroke-width="1.5" fill="none" stroke-linecap="round" opacity="0.35" />
            <ellipse cx="114" cy="161" rx="2.2" ry="1" fill="#fff" opacity="0.25" transform="rotate(-12 114 161)" />
          </g>

          <!-- Hair, in front. A full cap first, then the style's fringe. -->
          <g class="hair-front">
            <path
              d="M50 108 C42 64 70 28 120 26 C170 28 198 64 190 108 C186 93 180 86 172 82 C160 76 146 78 136 84 C124 76 108 76 96 84 C84 78 70 80 62 88 C58 92 54 100 50 108 Z"
              fill="url(#hair-{uid})"
            />

            <g class="hair-style" transform={hairFitTransform}>
            {#if hairIndex === 0}
              <!-- Full fringe overlay: the common cap's hidden hairline never
                   shows, and Fluff keeps a soft rounded crop silhouette. -->
              <path
                d="M50 102 C44 68 68 36 106 29 C100 45 98 59 104 70 C118 79 136 74 148 60 C154 50 158 40 160 32 C178 46 188 68 190 92 C190 100 187 106 182 109 C172 101 162 97 152 96 C140 89 126 89 114 95 C102 89 88 89 78 95 C66 98 56 100 50 102 Z"
                fill="url(#hair-{uid})"
              />
              <path d="M50 97 C46 108 48 119 55 127 C58 117 61 108 65 101 C60 97 55 96 50 97 Z" fill="url(#hair-{uid})" />
              <path d="M190 97 C194 108 192 119 185 127 C182 117 179 108 175 101 C180 97 185 96 190 97 Z" fill="url(#hair-{uid})" />
              <path d="M68 55 C82 41 103 32 124 32" stroke={hair.light} stroke-width="4.5" fill="none" stroke-linecap="round" opacity="0.42" />
            {:else if hairIndex === 1}
              <path
                d="M48 103 C43 125 45 151 54 175 C58 185 70 183 66 173 C60 151 60 128 65 107 Z"
                fill="url(#hair-{uid})"
              />
              <path
                d="M192 103 C197 125 195 151 186 175 C182 185 170 183 174 173 C180 151 180 128 175 107 Z"
                fill="url(#hair-{uid})"
              />
              <path
                d="M58 90 C78 79 100 78 120 83 C142 77 164 81 181 91 L178 98 C154 90 136 93 120 90 C99 86 80 91 62 98 Z"
                fill="url(#hair-{uid})"
              />
              <path d="M70 54 C85 39 107 31 130 33" stroke={hair.light} stroke-width="4.5" fill="none" stroke-linecap="round" opacity="0.42" />
              <path d="M108 76 C126 83 146 78 158 64" stroke={hair.dark} stroke-width="2" fill="none" stroke-linecap="round" opacity="0.28" />
            {:else if hairIndex === 2}
              <path
                d="M50 92 C44 118 44 148 40 178 C38 196 44 210 50 222 C56 205 54 184 56 162 C58 136 60 112 64 96 Z"
                fill="url(#hair-{uid})"
              />
              <path
                d="M190 92 C196 118 196 148 200 178 C202 196 196 210 190 222 C184 205 186 184 184 162 C182 136 180 112 176 96 Z"
                fill="url(#hair-{uid})"
              />
              <path
                d="M54 100 C50 66 78 33 122 28 C116 46 118 60 128 68 C144 80 164 70 178 53 C184 71 187 87 186 100 C160 94 132 103 106 110 C86 105 68 103 54 100 Z"
                fill="url(#hair-{uid})"
              />
              <path d="M101 33 C113 47 123 57 137 62" stroke={hair.dark} stroke-width="2.2" fill="none" stroke-linecap="round" opacity="0.3" />
              <path d="M74 58 C89 41 112 32 136 34" stroke={hair.light} stroke-width="4.5" fill="none" stroke-linecap="round" opacity="0.42" />
            {:else if hairIndex === 3}
              <path
                d="M120 28 C108 39 102 52 105 66 C112 72 118 74 120 74 C122 74 128 72 135 66 C138 52 132 39 120 28 Z"
                fill="url(#hair-{uid})"
                opacity="0.9"
              />
              <path d="M120 28 C112 40 109 52 112 66" stroke={hair.dark} stroke-width="2.6" fill="none" stroke-linecap="round" opacity="0.45" />
              <path d="M120 28 C128 40 131 52 128 66" stroke={hair.dark} stroke-width="2.6" fill="none" stroke-linecap="round" opacity="0.45" />
              <path d="M52 99 C47 120 51 140 62 154" stroke={hair.base} stroke-width="7" fill="none" stroke-linecap="round" />
              <path d="M188 99 C193 120 189 140 178 154" stroke={hair.base} stroke-width="7" fill="none" stroke-linecap="round" />
              <path d="M72 54 C87 40 108 31 128 31" stroke={hair.light} stroke-width="3.8" fill="none" stroke-linecap="round" opacity="0.42" />
              <path d="M164 55 C153 43 138 35 127 33" stroke={hair.light} stroke-width="3.2" fill="none" stroke-linecap="round" opacity="0.3" />
            {:else if hairIndex === 4}
              <g fill="url(#hair-{uid})">
                <circle cx="66" cy="90" r="18" />
                <circle cx="92" cy="79" r="19" />
                <circle cx="120" cy="76" r="20" />
                <circle cx="148" cy="80" r="19" />
                <circle cx="174" cy="91" r="18" />
                <circle cx="52" cy="116" r="12" />
                <circle cx="54" cy="138" r="10" />
                <circle cx="188" cy="116" r="12" />
                <circle cx="186" cy="138" r="10" />
              </g>
              <g fill="none" stroke={hair.light} stroke-width="2.2" stroke-linecap="round" opacity="0.34">
                <path d="M57 86 C63 78 71 76 79 80" />
                <path d="M84 72 C92 65 102 64 110 68" />
                <path d="M140 66 C149 63 158 68 162 76" />
                <path d="M166 84 C172 89 174 96 173 102" />
                <path d="M48 118 C46 124 48 130 52 134" />
                <path d="M192 118 C194 124 192 130 188 134" />
              </g>
            {:else if hairIndex === 5}
              <path
                d="M52 102 C48 68 74 34 118 28 C116 44 118 58 126 68 C140 82 160 76 172 60 C180 75 184 89 184 100 C164 93 146 100 126 105 C108 111 90 107 74 102 C64 100 58 100 52 102 Z"
                fill="url(#hair-{uid})"
              />
              <path
                d="M50 96 C44 120 52 132 46 154 C42 172 50 188 44 210 C50 218 60 216 58 204 C54 186 60 170 58 150 C56 130 58 112 62 98 Z"
                fill="url(#hair-{uid})"
              />
              <path
                d="M190 96 C196 120 188 132 194 154 C198 172 190 188 196 210 C190 218 180 216 182 204 C186 186 180 170 182 150 C184 130 182 112 178 98 Z"
                fill="url(#hair-{uid})"
              />
              <path d="M72 56 C86 41 109 31 133 33" stroke={hair.light} stroke-width="4.5" fill="none" stroke-linecap="round" opacity="0.42" />
              <path d="M103 70 C122 78 143 72 154 57" stroke={hair.dark} stroke-width="2" fill="none" stroke-linecap="round" opacity="0.3" />
              <path d="M52 80 C48 96 49 112 54 126" stroke={hair.light} stroke-width="2.4" fill="none" stroke-linecap="round" opacity="0.28" />
            {:else if hairIndex === 6}
              <path
                d="M52 102 C48 68 74 36 114 29 C106 44 104 58 110 68 C126 78 148 70 162 52 C172 68 177 86 178 100 C150 94 122 103 96 112 C82 108 64 104 52 102 Z"
                fill="url(#hair-{uid})"
              />
              <path d="M50 94 C46 108 48 122 55 134 C57 122 58 110 63 99 Z" fill="url(#hair-{uid})" />
              <path d="M190 94 C194 108 192 122 185 134 C183 122 182 110 177 99 Z" fill="url(#hair-{uid})" />
              <path d="M70 58 C84 42 106 32 130 33" stroke={hair.light} stroke-width="4.5" fill="none" stroke-linecap="round" opacity="0.42" />
              <path d="M108 68 C128 79 151 72 163 54" stroke={hair.dark} stroke-width="2" fill="none" stroke-linecap="round" opacity="0.3" />
            {:else if hairIndex === 7}
              <path
                d="M51 100 C47 66 73 35 112 29 C104 43 101 56 107 67 C95 77 77 87 58 92 Z"
                fill="url(#hair-{uid})"
              />
              <path
                d="M189 100 C193 66 167 35 128 29 C136 43 139 56 133 67 C145 77 163 87 182 92 Z"
                fill="url(#hair-{uid})"
              />
              <path d="M52 94 C48 114 52 132 60 148" stroke={hair.base} stroke-width="7" fill="none" stroke-linecap="round" />
              <path d="M188 94 C192 114 188 132 180 148" stroke={hair.base} stroke-width="7" fill="none" stroke-linecap="round" />
              <g fill="url(#hair-{uid})">
                <ellipse cx="57" cy="145" rx="15" ry="19" transform="rotate(-10 57 145)" />
                <ellipse cx="53" cy="171" rx="16" ry="19" transform="rotate(9 53 171)" />
                <ellipse cx="49" cy="197" rx="14" ry="17" transform="rotate(-8 49 197)" />
                <ellipse cx="47" cy="220" rx="12" ry="15" transform="rotate(8 47 220)" />
                <ellipse cx="183" cy="145" rx="15" ry="19" transform="rotate(10 183 145)" />
                <ellipse cx="187" cy="171" rx="16" ry="19" transform="rotate(-9 187 171)" />
                <ellipse cx="191" cy="197" rx="14" ry="17" transform="rotate(8 191 197)" />
                <ellipse cx="193" cy="220" rx="12" ry="15" transform="rotate(-8 193 220)" />
              </g>
              <g stroke={hair.dark} stroke-width="2.2" fill="none" stroke-linecap="round" opacity="0.4">
                <path d="M45 143 Q57 151 70 142" />
                <path d="M41 169 Q53 177 66 168" />
                <path d="M37 195 Q49 203 62 194" />
                <path d="M195 143 Q183 151 170 142" />
                <path d="M199 169 Q187 177 174 168" />
                <path d="M203 195 Q191 203 178 194" />
              </g>
              <g stroke={hair.light} stroke-width="2" fill="none" stroke-linecap="round" opacity="0.32">
                <path d="M48 151 C54 146 61 146 67 150" />
                <path d="M44 177 C50 172 57 172 63 176" />
                <path d="M192 151 C186 146 179 146 173 150" />
                <path d="M196 177 C190 172 183 172 177 176" />
              </g>
            {:else if hairIndex === 8}
              <path
                d="M51 100 C47 66 73 35 112 29 C104 43 101 56 107 67 C95 77 77 87 58 92 Z"
                fill="url(#hair-{uid})"
              />
              <path
                d="M189 100 C193 66 167 35 128 29 C136 43 139 56 133 67 C145 77 163 87 182 92 Z"
                fill="url(#hair-{uid})"
              />
              <path d="M52 96 C48 116 52 134 62 148" stroke={hair.base} stroke-width="7" fill="none" stroke-linecap="round" />
              <path d="M188 96 C192 116 188 134 178 148" stroke={hair.base} stroke-width="7" fill="none" stroke-linecap="round" />
              <path d="M69 54 C77 47 89 47 96 54" stroke={hair.light} stroke-width="3" fill="none" stroke-linecap="round" opacity="0.42" />
              <path d="M144 54 C151 47 163 47 171 54" stroke={hair.light} stroke-width="3" fill="none" stroke-linecap="round" opacity="0.42" />
            {:else if hairIndex === 9}
              <path
                d="M53 101 C49 68 75 36 116 29 C108 44 106 58 112 68 C128 78 150 70 164 52 C174 68 179 86 180 100 C152 94 124 104 98 112 C84 108 66 104 53 101 Z"
                fill="url(#hair-{uid})"
              />
              <path d="M50 94 C46 114 50 134 58 150 C60 138 60 122 64 104 Z" fill="url(#hair-{uid})" />
              <path d="M72 56 C86 41 108 31 132 33" stroke={hair.light} stroke-width="4.5" fill="none" stroke-linecap="round" opacity="0.42" />
              <path d="M56 96 C51 110 53 123 60 136" stroke={hair.dark} stroke-width="2.2" fill="none" stroke-linecap="round" opacity="0.26" />
            {:else if hairIndex === 10}
              <path
                d="M51 100 C47 66 73 35 112 29 C104 43 101 56 107 67 C95 77 77 87 58 92 Z"
                fill="url(#hair-{uid})"
              />
              <path
                d="M189 100 C193 66 167 35 128 29 C136 43 139 56 133 67 C145 77 163 87 182 92 Z"
                fill="url(#hair-{uid})"
              />
              <path d="M52 95 C48 114 52 132 58 146" stroke={hair.base} stroke-width="7" fill="none" stroke-linecap="round" />
              <path d="M188 95 C192 114 188 132 182 146" stroke={hair.base} stroke-width="7" fill="none" stroke-linecap="round" />
              <path d="M56 146 C42 158 34 181 37 204 C39 222 48 236 59 237 C67 237 71 229 65 221 C56 211 55 193 59 178 C63 164 63 154 56 146 Z" fill="url(#hair-{uid})" />
              <path d="M184 146 C198 158 206 181 203 204 C201 222 192 236 181 237 C173 237 169 229 175 221 C184 211 185 193 181 178 C177 164 177 154 184 146 Z" fill="url(#hair-{uid})" />
              <path d="M48 162 C43 182 45 201 53 216" stroke={hair.light} stroke-width="3" fill="none" stroke-linecap="round" opacity="0.35" />
              <path d="M192 162 C197 182 195 201 187 216" stroke={hair.light} stroke-width="3" fill="none" stroke-linecap="round" opacity="0.35" />
              <path d="M46 211 C52 218 60 219 66 214" stroke={hair.dark} stroke-width="2" fill="none" stroke-linecap="round" opacity="0.35" />
              <path d="M194 211 C188 218 180 219 174 214" stroke={hair.dark} stroke-width="2" fill="none" stroke-linecap="round" opacity="0.35" />
              <path d="M70 54 C84 40 106 31 128 32" stroke={hair.light} stroke-width="4.5" fill="none" stroke-linecap="round" opacity="0.4" />
            {:else if hairIndex === 11}
              <path
                d="M52 101 C48 68 74 36 116 29 C108 44 106 58 112 68 C128 78 150 70 164 52 C174 68 179 86 180 100 C152 94 124 104 98 112 C84 108 66 104 52 101 Z"
                fill="url(#hair-{uid})"
              />
              <path d="M50 94 C46 114 50 134 58 150 C60 138 60 122 64 104 Z" fill="url(#hair-{uid})" />
              <path d="M72 56 C86 41 108 31 132 33" stroke={hair.light} stroke-width="4.5" fill="none" stroke-linecap="round" opacity="0.42" />
              <path d="M59 96 C54 110 56 123 63 136" stroke={hair.dark} stroke-width="2.2" fill="none" stroke-linecap="round" opacity="0.26" />
            {:else if hairIndex === 12}
              <path
                d="M52 102 C48 68 74 36 116 29 C108 44 106 58 112 68 C128 78 150 70 164 52 C174 68 179 86 180 100 C154 94 128 102 104 111 C88 108 68 104 52 102 Z"
                fill="url(#hair-{uid})"
              />
              <path d="M50 94 C46 112 50 130 56 144 C59 133 60 117 64 103 Z" fill="url(#hair-{uid})" />
              <path d="M72 56 C86 41 108 31 132 33" stroke={hair.light} stroke-width="4.5" fill="none" stroke-linecap="round" opacity="0.42" />
              <path d="M60 92 C55 104 57 118 62 130" stroke={hair.dark} stroke-width="2.2" fill="none" stroke-linecap="round" opacity="0.28" />
              <path d="M110 68 C99 82 91 94 88 106" stroke={hair.dark} stroke-width="2" fill="none" stroke-linecap="round" opacity="0.22" />
              <path d="M52 96 C46 120 50 148 44 174 C41 194 48 210 58 220 C64 208 60 190 63 170 C66 146 65 118 68 100 Z" fill="url(#hair-{uid})" />
              <path d="M188 96 C194 120 190 148 196 174 C199 194 192 210 182 220 C176 208 180 190 177 170 C174 146 175 118 172 100 Z" fill="url(#hair-{uid})" />
              <path d="M56 182 C50 196 56 210 62 220 C68 208 64 194 70 182 Z" fill="url(#hair-{uid})" />
              <path d="M184 182 C190 196 184 210 178 220 C172 208 176 194 170 182 Z" fill="url(#hair-{uid})" />
              <path d="M56 125 C52 150 54 176 50 196" stroke={hair.light} stroke-width="2.8" fill="none" stroke-linecap="round" opacity="0.3" />
              <path d="M184 125 C188 150 186 176 190 196" stroke={hair.light} stroke-width="2.8" fill="none" stroke-linecap="round" opacity="0.3" />
            {:else if hairIndex === 13}
              <path
                d="M52 98 C47 66 73 34 118 28 C162 30 191 54 190 92 C180 88 168 86 158 88 C146 84 132 84 120 88 C108 84 94 84 82 88 C70 86 60 90 52 98 Z"
                fill="url(#hair-{uid})"
              />
              <path d="M50 92 C44 120 47 152 43 184 C41 200 46 212 52 218 C58 206 56 188 58 170 C60 144 60 118 64 98 Z" fill="url(#hair-{uid})" />
              <path d="M190 92 C196 120 193 152 197 184 C199 200 194 212 188 218 C182 206 184 188 182 170 C180 144 180 118 176 98 Z" fill="url(#hair-{uid})" />
              <path d="M70 84 C90 78 108 78 124 82" stroke={hair.light} stroke-width="3.8" fill="none" stroke-linecap="round" opacity="0.38" />
              <path d="M54 108 C49 134 52 162 50 188" stroke={hair.light} stroke-width="2.4" fill="none" stroke-linecap="round" opacity="0.26" />
              <path d="M186 108 C191 134 188 162 190 188" stroke={hair.light} stroke-width="2.4" fill="none" stroke-linecap="round" opacity="0.26" />
            {/if}
            </g>
          </g>

          <!-- A tiny bit of treasure -->
          <g transform={hairFitTransform}>
          {#if hairIndex === 1}
            <g transform="translate(163 67) rotate(14)" fill="#e9bb6c">
              <path d="M0 -7 L2 -2 L7.4 -1.4 L3.3 2.1 L4.5 7.4 L0 4.4 L-4.5 7.4 L-3.3 2.1 L-7.4 -1.4 L-2 -2 Z" />
              <circle cx="0" cy="0" r="1.3" fill="#fff4d6" />
            </g>
          {:else if hairIndex === 3}
            <g fill="#f3d59e" opacity="0.95">
              <circle cx="100" cy="21" r="2.8" />
              <circle cx="141" cy="18" r="2.4" />
              <circle cx="130" cy="7" r="1.8" />
            </g>
          {:else if hairIndex === 4}
            <g transform="translate(173 57) rotate(-12)" fill="#e9bb6c">
              <path d="M0 -6 L1.7 -1.8 L6.2 -1.2 L2.8 1.8 L3.8 6.2 L0 3.7 L-3.8 6.2 L-2.8 1.8 L-6.2 -1.2 L-1.7 -1.8 Z" />
            </g>
          {:else if hairIndex === 5}
            <g transform="translate(56 77) rotate(-14)" fill="#e9bb6c">
              <path d="M0 3.6 C-4.6 -0.7 -3.1 -5.5 0 -4.2 C3.1 -5.5 4.6 -0.7 0 3.6 Z" />
            </g>
          {:else if hairIndex === 7}
            <g fill="#e9bb6c">
              <path d="M41 230 Q49 238 57 231 L55 236 Q49 241 43 235 Z" />
              <path d="M183 230 Q191 238 199 231 L197 236 Q191 241 185 235 Z" />
            </g>
          {:else if hairIndex === 8}
            <g fill="#f3d59e">
              <circle cx="79" cy="12" r="2.4" />
              <circle cx="161" cy="12" r="2.4" />
              <path d="M66 48 Q79 55 92 48" stroke="#e9bb6c" stroke-width="3" fill="none" stroke-linecap="round" />
              <path d="M148 48 Q161 55 174 48" stroke="#e9bb6c" stroke-width="3" fill="none" stroke-linecap="round" />
            </g>
          {:else if hairIndex === 9}
            <g transform="translate(181 54) rotate(8)">
              <rect x="-7" y="-4" width="14" height="8" rx="4" fill="#e9bb6c" />
              <path d="M-3 -4 L-3 4 M3 -4 L3 4" stroke="#c79a52" stroke-width="1" />
            </g>
          {:else if hairIndex === 10}
            <g fill="#e9bb6c">
              <rect x="47" y="141" width="17" height="8" rx="4" transform="rotate(-12 55 145)" />
              <rect x="176" y="141" width="17" height="8" rx="4" transform="rotate(12 185 145)" />
            </g>
          {:else if hairIndex === 11}
            <g fill="#f3d59e">
              <circle cx="102" cy="24" r="2.3" />
              <circle cx="138" cy="24" r="2.3" />
              <path d="M108 35 Q120 42 132 35" stroke="#e9bb6c" stroke-width="3.5" fill="none" stroke-linecap="round" />
            </g>
          {:else if hairIndex === 13}
            <g transform="translate(64 76) rotate(-12)" fill="#e9bb6c">
              <path d="M0 -6 L1.7 -1.8 L6.2 -1.2 L2.8 1.8 L3.8 6.2 L0 3.7 L-3.8 6.2 L-2.8 1.8 L-6.2 -1.2 L-1.7 -1.8 Z" />
            </g>
          {/if}
          </g>
        </g>
      </g>
    </g>
  </svg>
</div>

<style>
  .avatar-shell {
    position: relative;
    width: 100%;
    display: block;
    line-height: 0;
  }

  .avatar-svg {
    width: 100%;
    height: auto;
    overflow: visible;
  }

  .breathe {
    transform-box: view-box;
    transform-origin: 120px 258px;
  }

  .animate .breathe {
    animation: breathe 6.4s ease-in-out infinite;
  }

  .head-sway {
    transform-box: view-box;
    transform-origin: 120px 198px;
  }

  .animate .head-sway {
    animation: sway 10.5s ease-in-out infinite;
  }

  .eye {
    transform-box: fill-box;
    transform-origin: center;
    transition: transform 0.16s ease;
  }

  .eye.closed {
    transform: scaleY(0.06);
  }

  .brow {
    transform-box: fill-box;
    transform-origin: center;
    transition: transform 0.32s cubic-bezier(0.22, 0.9, 0.3, 1);
  }

  .pout .brow-l {
    transform: translateY(-1.5px) rotate(4deg);
  }

  .pout .brow-r {
    transform: translateY(-1.5px) rotate(-4deg);
  }

  .blush {
    opacity: calc(0.18 + var(--blush, 0.35) * 0.82);
    transition: opacity 0.4s ease;
  }

  .blush-lines {
    opacity: calc(var(--blush, 0.35) * 0.55);
    transition: opacity 0.4s ease;
  }

  .freckles {
    opacity: calc(0.22 + var(--blush, 0.35) * 0.14);
  }

  .mouth-neutral,
  .mouth-pout {
    transform-box: fill-box;
    transform-origin: center;
    transition: opacity 0.28s ease, transform 0.38s cubic-bezier(0.22, 1.4, 0.36, 1);
  }

  .mouth-pout {
    opacity: 0;
    transform: scale(0.66);
  }

  .pout .mouth-neutral {
    opacity: 0;
    transform: scale(1.06);
  }

  .pout .mouth-pout {
    opacity: 1;
    transform: scale(1);
  }

  @keyframes breathe {
    0%,
    100% {
      transform: scale(1, 1);
    }
    50% {
      transform: scale(1.008, 1.016);
    }
  }

  @keyframes sway {
    0%,
    100% {
      transform: rotate(-1.1deg) translateY(0);
    }
    50% {
      transform: rotate(1.1deg) translateY(-1px);
    }
  }

  @media (prefers-reduced-motion: reduce) {
    .animate .breathe,
    .animate .head-sway {
      animation: none !important;
    }
  }
</style>
