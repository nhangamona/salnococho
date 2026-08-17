# SALNOCOCHO

Aplicativo Android para validação de fornecimento de sal mineral no cocho, com comprovação por geofencing.

## Objetivo

Capturar, de forma **offline-first**, a comprovação de que o animal recebeu sal no cocho, através de:

- **Foto** do momento da aplicação
- **Localização** (GPS)
- **Data e hora** do registro
- **Geofencing** — o registro só pode ser efetuado quando o dispositivo está dentro da área delimitada do cocho
- **Dashboard** com visualização dos pontos registrados

O app precisa funcionar em zonas rurais sem cobertura de internet, sincronizando os dados assim que houver conexão disponível.

## Arquitetura

```
[App Android - Kotlin]
  CameraX + FusedLocationProvider + GeofencingClient + Room (SQLite offline)
        ↓ sync quando houver rede
[Backend - Python/FastAPI]
  Recebe, valida, armazena
        ↓
[Dashboard - Python/Streamlit ou Dash]
  Visualização dos pontos de comprovação
```

### Por que essa divisão?

- **App em Kotlin nativo**: geofencing confiável em background (`GeofencingClient`), acesso direto a câmera (`CameraX`) e localização (`FusedLocationProviderClient`), e persistência local offline-first (`Room`). Frameworks Python-para-Android (Kivy/BeeWare) foram descartados por exigirem pontes frágeis para essas APIs nativas, especialmente críticas para geofencing em background.
- **Backend e dashboard em Python**: API de sincronização (FastAPI) e visualização de dados (Streamlit/Dash), onde Python é produtivo e adequado.

## Estrutura do repositório

```
salnococho/
├── app/              # App Android (Kotlin)
├── backend/
│   ├── api/          # API de sincronização (FastAPI)
│   └── dashboard/     # Dashboard de visualização
├── docs/
│   └── geofence-tests.md   # Registros de testes de precisão de GPS em campo
├── .gitignore
└── README.md
```

## Requisitos técnicos de geofencing

- **API**: `Geofencing API` do Google Play Services (combina GPS, Wi-Fi e torres de celular; otimizada para bateria e dispara offline).
- **Raio mínimo recomendado**: 50–100m ao redor do cocho, a confirmar com testes de campo (ver `docs/geofence-tests.md`).
- **SDK mínimo**: Android 8 (API 26), cobrindo dispositivos de 2018 em diante.
- **Permissões**: `ACCESS_BACKGROUND_LOCATION` necessária se o geofence deve disparar com o app em background (Android 10+).

## Como rodar (backend)

```bash
cd backend
python -m venv venv
source venv/bin/activate  # Windows: venv\Scripts\activate
pip install -r requirements.txt
uvicorn api.main:app --reload
```

## Como rodar (app)

Abrir a pasta `app/` no Android Studio e executar em um dispositivo físico ou emulador com Google Play Services.

## Status do projeto

Em desenvolvimento — MVP inicial.

## Licença

A definir.
