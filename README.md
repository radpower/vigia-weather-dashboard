<p align="center">
  <img src="./assets/hero-v3.svg" alt="Vigia — Painel Meteorológico & Preparação Offline" width="100%" />
</p>

<p align="center">
  <samp>
    <a href="https://radpower.github.io/vigia-weather-dashboard/"><strong>demo ao vivo ↗</strong></a> ·
    <a href="#funcionalidades">funcionalidades</a> ·
    <a href="#arquitetura-offline">arquitetura</a> ·
    <a href="#executar">executar</a> ·
    <a href="#limitações">limitações</a> ·
    <a href="#english-summary">english</a>
  </samp>
</p>

<br />

Aplicação web instalável (**PWA**) para acompanhar avisos meteorológicos oficiais em Portugal, previsão horária, mapa interativo, interrupções programadas da rede elétrica e preparação pessoal para emergências — com funcionamento offline.

<br />

### Interface ao Vivo

<p align="center">
  <img src="./assets/screenshot-dashboard.png?v=2" alt="Vigia — Painel Meteorológico ao Vivo (Figueira da Foz · IPMA)" width="100%" />
</p>

<p align="center">
  <img src="./assets/screenshot-forecast.png" alt="Vigia — Previsão Horária, Avisos IPMA e Mapa" width="49%" />
  <img src="./assets/screenshot-preparedness.png" alt="Vigia — Plano Pessoal e Preparação Offline" width="49%" />
</p>

<br />

### Arquitetura Offline

<p align="center">
  <img src="./assets/sources-v2.svg" alt="Fontes de Dados IPMA, Open-Meteo, Windy, E-REDES e Service Worker Offline" width="100%" />
</p>

<br />

### Funcionalidades

- **Avisos IPMA & Open-Meteo:** alertas meteorológicos oficiais combinados com previsão horária por modelo.
- **Mapa Interativo Windy:** visualização meteorológica em tempo real diretamente no painel.
- **Interrupções E-REDES:** consulta de interrupções programadas da rede elétrica.
- **Offline-First & Plano Pessoal:** cache via Service Worker e plano de emergência guardado localmente no dispositivo.
- **Notícias & Alerta Sonoro:** acompanhamento de fontes portuguesas com alerta sonoro enquanto a página está ativa.

### Executar

Serve esta pasta com qualquer servidor HTTP estático (ex.: `npx serve .` ou `python -m http.server`). Para instalação como PWA e funcionamento offline fora de `localhost`, utiliza HTTPS.

### Limitações

A previsão e os avisos são dados de fontes externas, sujeitos a falhas e atualização em intervalos próprios. As interrupções programadas não mostram avarias não programadas. O alerta sonoro não funciona com a página fechada. O projeto não substitui os avisos oficiais.

A versão pública utiliza coordenadas de referência da cidade da Figueira da Foz. As preferências e o plano pessoal são locais ao navegador.

---

### English Summary

**Vigia** is an installable, offline-capable weather and emergency preparedness PWA built for Portugal. It combines official **IPMA** warnings, **Open-Meteo** hourly forecasts, an embedded **Windy** radar map, **E-REDES** scheduled power outage tracking, and a locally stored personal emergency checklist backed by a Service Worker cache.
