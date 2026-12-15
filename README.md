### Victor Hugo Dantas

Estudante de Ciência da Computação no CEUB, em Brasília, e estagiário de
geoprocessamento na ANEEL.

Comecei a programar na faculdade e hoje estudo três coisas que acabam se
cruzando nos meus projetos: desenvolvimento fullstack com Python e Java,
segurança e dados geográficos. No estágio lido com mapas e bases do setor
elétrico. Nos projetos, gosto de entregar algo que dá pra ver funcionando:
demo no ar, teste rodando no CI e log que explica o que aconteceu.

```text
$ docker compose ps
NAME          STACK                              STATUS
ponto-geo     FastAPI, PostgreSQL, Leaflet       up (Render)
med-control   Flask, Prometheus, Grafana         up (CI passando)
gridtrap      Modbus, Redis, PostGIS, React      em construção
```

**Projetos**

- [ponto-geo](https://github.com/VictorHugoDantas/ponto-geo): ponto eletrônico
  que só aceita a batida dentro do raio do local de trabalho, com geofencing
  pela fórmula de Haversine e painel administrativo.
  [Demo](https://ponto-geo.onrender.com)
- [med-control](https://github.com/VictorHugoDantas/med-control): controle de
  remédios para idosos e cuidadores. API REST com métricas no Prometheus,
  logs no Loki, dashboard no Grafana e pipeline com Bandit e Trivy.
- **gridtrap** (em breve): honeypot que simula uma subestação de energia,
  registra ataques aos protocolos industriais e mostra a origem deles num mapa.

**Com o que trabalho**

Python (FastAPI, Flask) · Java (Spring Boot) · PostgreSQL e PostGIS ·
Docker · GitHub Actions · Prometheus e Grafana

**Estudando agora:** segurança de aplicações web e de redes industriais.

**Faculdade:** os trabalhos das disciplinas têm a tag `ceub`.
[Ver todos](https://github.com/VictorHugoDantas?tab=repositories&q=topic%3Aceub)

**Contato:** [LinkedIn](https://www.linkedin.com/in/victor-hugo-dantas-a50167359/) · victaobsb@gmail.com
