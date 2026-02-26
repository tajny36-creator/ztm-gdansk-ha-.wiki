To mój pierwszy projekt i staram sie go ulepszac caly czas, ponizej kod przykladowy dla karty markdown
type: markdown
title: 🚏 Kościuszki 01 — przystanek 2172
refresh_interval: 60
content: |
  {% set deps = state_attr('sensor.ztm_kosciuszki_01', 'odjazdy') %}
  {% set upd = state_attr('sensor.ztm_kosciuszki_01', 'ostatnia_aktualizacja') %}

  {% if deps %}
  | Linia | Kierunek | Planowy | Rzeczywisty | Za | Status |
  |:---:|---|:---:|:---:|---:|:---:|
  {% for d in deps -%}
  | **{{ d.linia }}** | {{ d.kierunek }} | {{ d.odjazd }} | {{ d.rzeczywisty }} | **{{ d.za_minuty }} min** | {{ '🟢' if d.opoznienie == 'na czas' else '🔴' if '+' in d.opoznienie else '🔵' }} {{ d.opoznienie }} |
  {% endfor %}
  {% else %}
  ⚠️ _Brak danych o odjazdach._
  {% endif %}

  ---
  {% if upd %}
  🕐 _Aktualizacja: {{ upd | as_datetime | as_timestamp | timestamp_custom('%H:%M:%S') }}_
  {% endif %}
