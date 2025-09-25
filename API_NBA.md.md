# 🔌 API de la NBA

El proyecto utiliza el endpoint principal:

- Este conecta con la API oficial de estadísticas de la NBA, obteniendo datos en tiempo real de todos los jugadores por temporada.
La información se transforma en un DataFrame con Pandas para luego generar gráficos interactivos.

```python
from nba_api.stats.endpoints import leaguedashplayerstats


