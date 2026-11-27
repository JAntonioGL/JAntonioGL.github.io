---
layout: default
title: Descargas — YoVerifico
description: Descarga la app oficial de YoVerifico para Android. Evita multas y gestiona tu verificación vehicular.
section: descargas
permalink: /descargas
---

# Descarga YoVerifico

¡Estás a un paso de tener el control total de tu verificación vehicular!

Descarga la aplicación oficial y más reciente de YoVerifico. Es la única forma de asegurarte de recibir todas las actualizaciones, nuevas funciones y los recordatorios a tiempo.

<div id="redirectNotice" class="redirect-notice" style="display: none;" role="status" aria-live="polite">
  <span class="redirect-spinner" aria-hidden="true"></span>
  <span><strong>Abriendo Google Play Store…</strong> Si no te redirige en unos segundos, toca el botón de descarga abajo.</span>
</div>

<div class="card-grid" style="margin-top: 2rem; display: grid; grid-template-columns: 1fr 1fr; gap: 1.5rem; max-width: 900px; margin-left: auto; margin-right: auto;">

  <!-- Android -->
  <div class="card" style="padding: 2rem;">
    <h3 style="text-align: center;">Disponible para Android</h3>
    <p class="muted" style="text-align: center;">Haz clic en el botón para ir directamente a la tienda oficial de Google Play.</p>

    <div style="text-align: center; margin: 1.5rem 0;">
      <a id="btnGooglePlay" href="https://play.google.com/store/apps/details?id=com.yoverifico.app" target="_blank" rel="noopener noreferrer">
        <img src="https://play.google.com/intl/en_us/badges/static/images/badges/es-419_badge_web_generic.png"
             alt="Descárgalo en Google Play"
             style="width: 100%; max-width: 250px;">
      </a>
    </div>

    <p class="muted" style="font-size: 0.9rem; text-align: center; margin-top: 1rem;">
      <strong>Aviso de seguridad:</strong> No ofrecemos archivos <code>.apk</code> ni betas públicas en otros sitios.<br>
      La Google Play Store es nuestro único canal oficial de descarga.
    </p>
  </div>

  <!-- iOS -->
  <div class="card" style="padding: 2rem; opacity: 0.8;">
    <h3 style="text-align: center;">Próximamente en iOS</h3>
    <p class="muted" style="text-align: center;">Disponible próximamente en App Store para iPhone y iPad.</p>

    <div style="text-align: center; margin: 1.5rem 0;">
      <img src="https://developer.apple.com/assets/elements/badges/download-on-the-app-store.svg"
           alt="Disponible en App Store próximamente"
           style="width: 100%; max-width: 220px; opacity: 0.6;">
    </div>

    <p class="muted" style="font-size: 0.9rem; text-align: center;">
      Actualmente disponible solo para Android.  
      ¡Estamos trabajando para llegar pronto a iOS!
    </p>
  </div>

</div>

<style>
  .redirect-notice {
    display: flex;
    align-items: center;
    justify-content: center;
    gap: 0.75rem;
    max-width: 900px;
    margin: 1.25rem auto 0;
    padding: 0.85rem 1.1rem;
    background: #ECFEFF;
    border: 1px solid #0EA5A3;
    color: #0B1B1D;
    border-radius: 0.85rem;
    font-size: 0.95rem;
  }
  .redirect-spinner {
    width: 18px;
    height: 18px;
    flex-shrink: 0;
    border: 2.5px solid rgba(15, 118, 110, 0.25);
    border-top-color: #0F766E;
    border-radius: 50%;
    animation: yvSpin 0.8s linear infinite;
  }
  @keyframes yvSpin {
    to { transform: rotate(360deg); }
  }
  @media (max-width: 768px) {
    .card-grid {
      grid-template-columns: 1fr;
    }
  }
</style>

<script>
(function () {
  const API_EVENTO_URL = "https://api.yoverifico.com.mx/api/metricas/descargas/evento";
  const ANDROID_PLAY_URL = "https://play.google.com/store/apps/details?id=com.yoverifico.app";
  const RETARDO_ANDROID_MS = 1500;
  const TIMEOUT_METRICA_MS = 1200;

  function esperar(ms) {
    return new Promise(function (resolve) {
      setTimeout(resolve, ms);
    });
  }

  function obtenerParametros() {
    try {
      return new URLSearchParams(window.location.search);
    } catch (_) {
      return new URLSearchParams();
    }
  }

  function obtenerOrigen(params) {
    let raw =
      params.get("ref") ||
      params.get("origen") ||
      params.get("utm_campaign") ||
      params.get("utm_source");

    if (!raw && params.has("qr")) {
      raw = params.get("qr") || "qr";
    }

    if (!raw) return "directo";

    const limpio = String(raw)
      .trim()
      .toLowerCase()
      .replace(/[^a-z0-9_-]/g, "")
      .slice(0, 64);

    return limpio || "directo";
  }

  function enviarEvento(origen, evento) {
    try {
      const controller = typeof AbortController !== "undefined" ? new AbortController() : null;
      const timer = controller
        ? setTimeout(function () { controller.abort(); }, TIMEOUT_METRICA_MS)
        : null;

      return fetch(API_EVENTO_URL, {
        method: "POST",
        headers: { "Content-Type": "application/json" },
        body: JSON.stringify({ origen: origen, evento: evento }),
        keepalive: true,
        signal: controller ? controller.signal : undefined
      })
        .catch(function () {})
        .finally(function () {
          if (timer) clearTimeout(timer);
        });
    } catch (_) {
      return Promise.resolve();
    }
  }

  document.addEventListener("DOMContentLoaded", function () {
    const params = obtenerParametros();
    const origen = obtenerOrigen(params);
    const noRedirect = params.get("noredirect") === "1";
    const userAgent = navigator.userAgent || navigator.vendor || window.opera || "";
    const esAndroid = /android/i.test(userAgent);

    let autoRedirectCancelado = false;
    let ultimoClickTs = 0;

    // 1) Registrar siempre la vista a la página de descargas
    const promesaVista = enviarEvento(origen, "page_view");

    // 2) Registrar clic manual en el botón de Google Play
    const btnPlay = document.getElementById("btnGooglePlay");
    const notice = document.getElementById("redirectNotice");

    if (btnPlay) {
      btnPlay.addEventListener("click", function () {
        autoRedirectCancelado = true;
        if (notice) notice.style.display = "none";

        const ahora = Date.now();
        if (ahora - ultimoClickTs > 2000) {
          ultimoClickTs = ahora;
          enviarEvento(origen, "click_play_store");
        }
      });
    }

    // 3) Si es Android → mostrar aviso, esperar retardo para asegurar métrica y redirigir
    if (esAndroid && !noRedirect) {
      if (notice) notice.style.display = "flex";

      Promise.all([
        esperar(RETARDO_ANDROID_MS),
        Promise.race([promesaVista, esperar(RETARDO_ANDROID_MS)])
      ]).then(function () {
        if (autoRedirectCancelado) return;

        Promise.race([
          enviarEvento(origen, "auto_redirect_play"),
          esperar(800)
        ]).finally(function () {
          if (!autoRedirectCancelado) {
            window.location.href = ANDROID_PLAY_URL;
          }
        });
      });
    }
  });
})();
</script>
