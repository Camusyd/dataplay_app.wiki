📚 Wiki – DataPlay

Bienvenido al Wiki oficial de DataPlay, una plataforma que combina analítica de datos deportivos con educación tecnológica. Aquí encontrarás la documentación del proyecto, su funcionamiento y la visión de futuro.

📑 Índice

[Introducción](https://github.com/Camusyd/dataplay_app/wiki/_new#introducci%C3%B3n)

[Arquitectura del Proyecto](https://github.com/Camusyd/dataplay_app/wiki/_new#arquitectura-del-proyecto)

[Instalación Local](https://github.com/Camusyd/dataplay_app/wiki/_new#instalaci%C3%B3n-local)

[Uso del Dashboard](https://github.com/Camusyd/dataplay_app/wiki/_new#uso-del-dashboard)

[Estructura del Repositorio](https://github.com/Camusyd/dataplay_app/wiki/_new#estructura-del-repositorio)

[API de la NBA](https://github.com/Camusyd/dataplay_app/wiki/_new#api-de-la-nba)

[Visualizaciones y Filtros](https://github.com/Camusyd/dataplay_app/wiki/_new#visualizaciones-y-filtros)

[Exportación de Datos](https://github.com/Camusyd/dataplay_app/wiki/_new#exportaci%C3%B3n-de-datos)

[Integración con la Web](https://github.com/Camusyd/dataplay_app/wiki/_new#integraci%C3%B3n-con-la-web)

[Escalabilidad y Futuro](https://github.com/Camusyd/dataplay_app/wiki/_new#escalabilidad-y-futuro)

[Contribuir](https://github.com/Camusyd/dataplay_app/wiki/_new#contribuir)

🏀 Introducción

DataPlay es una aplicación que permite analizar estadísticas ofensivas de jugadores de la NBA en tiempo real.
Está pensada tanto para usuarios interesados en el deporte como para estudiantes de ciencia de datos que quieran aprender a manipular, visualizar y exportar información deportiva.

🧱 Arquitectura del Proyecto

Frontend:

HTML5, CSS3 y JavaScript.

Integración del dashboard vía iframe.

Desplegado en GitHub Pages.

Backend:

Streamlit para crear la interfaz interactiva.

Pandas para procesar datos.

nba_api para conectarse con los servidores de la NBA.

Plotly Express para visualizaciones interactivas.

ReportLab para exportación a PDF.

Desplegado en Streamlit Cloud.

⚙️ Instalación Local

Requisitos:

Python 3.9+

pip

Pasos:

git clone https://github.com/tu_usuario/dataplay_app.git
cd dataplay_app
pip install -r requirements.txt
streamlit run app.py

📊 Uso del Dashboard

Selecciona temporada y tipo de competición (Regular / Playoffs).

Filtra por equipo o jugador.

Observa gráficos interactivos:

Top 15 en puntos, asistencias y triples.

Dispersión de minutos vs efectividad.

Descarga los datos filtrados en CSV o PDF.

📂 Estructura del Repositorio

index.html → Página principal.

cursos.html → Cursos de analítica deportiva.

dashboard.html → Dashboard embebido.

app.py → Código principal de Streamlit.

styles.css → Estilos de la web.

script.js → Interactividad de la web.

requirements.txt → Dependencias del proyecto.

🔌 API de la NBA

El proyecto utiliza el endpoint:

from nba_api.stats.endpoints import leaguedashplayerstats


Este conecta con la API oficial de estadísticas de la NBA, obteniendo datos en tiempo real de todos los jugadores por temporada.
La información se transforma en un DataFrame con Pandas para luego generar gráficos interactivos.

📈 Visualizaciones y Filtros

Top 15 en PTS, AST, FG3M

Gráfico de dispersión: Minutos vs FG%

Filtros dinámicos: Temporada, equipo, jugador, tipo de temporada

🧾 Exportación de Datos

El dashboard ofrece:

Descarga en CSV → Datos tabulares para Excel o Google Sheets.

Descarga en PDF → Reporte personalizado con estadísticas seleccionadas.

🌐 Integración con la Web

El dashboard está alojado en Streamlit Cloud.

Se integra en el sitio web usando un iframe en dashboard.html.

El sitio completo se despliega en GitHub Pages.

🚀 Escalabilidad y Futuro

DataPlay no solo es un dashboard, es una plataforma educativa que busca crecer hacia:

Inclusión de otros deportes: fútbol, hockey, béisbol.

Módulos de Machine Learning e IA para predicciones (ej. rendimiento de jugadores, probabilidad de victoria).

Cursos interactivos de analítica deportiva y programación.

Servicios premium para empresas deportivas, entrenadores y scouts.

🤝 Contribuir

Haz un fork del repositorio.

Crea una rama con tu feature:

git checkout -b feature/nueva-funcionalidad


Haz commits y abre un pull request.
