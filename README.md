<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/assets/banner-dark.svg">
    <img alt="AgriPay web app: farms, crop stages, satellite and sensor data, and milestone funding." src="docs/assets/banner-light.svg" width="100%">
  </picture>
</p>

<p align="center">
  <a href="https://agripay.netlify.app"><img alt="Live app" src="https://img.shields.io/badge/live%20app-agripay.netlify.app-4cdf20?style=flat-square&labelColor=111b0e&logo=netlify&logoColor=white"></a>
  <img alt="React 19" src="https://img.shields.io/badge/React-19-4cdf20?style=flat-square&labelColor=111b0e&logo=react&logoColor=white">
  <img alt="Vite 7" src="https://img.shields.io/badge/Vite-7-4cdf20?style=flat-square&labelColor=111b0e&logo=vite&logoColor=white">
  <img alt="Supabase" src="https://img.shields.io/badge/Supabase-auth%20%C2%B7%20db%20%C2%B7%20functions-4cdf20?style=flat-square&labelColor=111b0e&logo=supabase&logoColor=white">
  <img alt="Leaflet" src="https://img.shields.io/badge/Leaflet-maps-4cdf20?style=flat-square&labelColor=111b0e&logo=leaflet&logoColor=white">
  <img alt="ethers 5 on Sepolia" src="https://img.shields.io/badge/ethers%205-Sepolia-4cdf20?style=flat-square&labelColor=111b0e&logo=ethereum&logoColor=white">
</p>

<p align="center">
  <a href="#screens">Screens</a> ·
  <a href="#what-each-role-can-do">Roles</a> ·
  <a href="#where-the-data-comes-from">Data sources</a> ·
  <a href="#funding-a-milestone">Funding</a> ·
  <a href="#run-it-locally">Run it</a>
</p>

This is the web app of [AgriPay](https://github.com/Agri-Pay), our senior year project at LUMS. Farmers map their fields and log how their crop is growing, the app pulls satellite and sensor data for each field, and an admin funds each crop milestone into an escrow contract that pays the farmer once the milestone is verified. The verification itself and the payment release happen in the [compute service](https://github.com/Agri-Pay/ml-models).

## Screens

<table>
  <tr>
    <td width="50%"><img src="docs/screenshots/farms.jpg" alt="My Farms page with farm cards and map thumbnails"></td>
    <td width="50%"><img src="docs/screenshots/crop-stages.jpg" alt="Crop stages of a wheat farm with logged growth stages and verified milestones"></td>
  </tr>
  <tr>
    <td><b>Farms.</b> Each farm is a polygon the farmer drew or imported from KML.</td>
    <td><b>Crop stages.</b> The farmer logs each growth stage with a photo and notes.</td>
  </tr>
  <tr>
    <td><img src="docs/screenshots/payments.jpg" alt="Payments page for one farm showing milestone payments"></td>
    <td><img src="docs/screenshots/public-farm.jpg" alt="Public farm page with an NDVI trend chart"></td>
  </tr>
  <tr>
    <td><b>Payments.</b> Milestone amounts, status, and links to the wallet on Etherscan.</td>
    <td><b>Public farm page.</b> Anyone can open a public farm's insights from the landing page.</td>
  </tr>
</table>

## What each role can do

Every account is a `farmer` or an `admin`, and each gets their own dashboard.

**Farmers**
- Create a farm by drawing its boundary on a map or uploading a KML file, and choose whether it is listed publicly.
- Start a crop cycle and log each growth stage with its date, field inputs, a photo, and notes.
- Mark a milestone as done with a photo, which sends it to an admin for verification.
- See satellite indices, sensor readings, and drone imagery for each farm. Drone GeoTIFFs can be uploaded in resumable chunks or imported from Google Drive, viewed as bands or indices like NDVI, and run through the plant counter.
- Link a Web3Auth wallet to receive payments.

**Admins**
- See all farms and their crop cycles from the admin dashboard.
- Run verification on a milestone that a farmer marked as done, read the per-source breakdown, and approve or reject it.
- Fund a milestone from a wallet (see below). Admins cannot create farms.

**Anyone**
- Browse public farms on the landing page and open a farm's insights page with its NDVI chart.

## Where the data comes from

| Source | What it gives us | How the app reaches it |
| --- | --- | --- |
| Supabase | Login, profiles, farms, crop cycles, milestones, stage inputs, photos | `@supabase/supabase-js`, plus Edge Functions for actions with rules (`start-crop-cycle`, `update-milestone-status`) |
| Sentinel Hub | NDVI, SAVI, LAI, NDMI, and NDWI for the farm polygon | The `sentinel-auth` Edge Function hands the browser a token, and the browser calls the catalog and process APIs |
| AgroMonitoring | Current weather, soil data, UV index, and NDVI history | Through the `agromonitoring-proxy` Edge Function |
| ThingsBoard | Soil moisture and temperature from field sensors | `thingsboard-telemetry` reads them, and `thingsboard-publish` writes satellite stats back to a virtual sensor device so all readings sit in one place |
| Compute service | Drone imagery, plant counts, milestone verification | Our FastAPI server, set by `VITE_COMPUTE_API_URL` |
| TiTiler | Map tiles and statistics for drone GeoTIFFs | Set by `VITE_TITILER_URL` |
| Mapbox | Static satellite thumbnails of each farm | Static Images API |

A [GitHub Action](.github/workflows) runs the `satellite-data-scheduler` Edge Function every day at 06:00 UTC to keep satellite data current. The Edge Function code is not in this repo.

## Funding a milestone

Payments run on the Sepolia testnet with a mock USDT token (6 decimals) that anyone can mint, so the whole flow can be tried without real money. The funder logs in with Web3Auth, and the Fund button on the payments page does the rest:

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/assets/funding-dark.svg">
    <img alt="The funder logs in with Web3Auth, then the browser sends three transactions: mint test USDT, approve CropEscrow, and deposit. Once the deposit confirms, the app asks the oracle on the compute service to release the milestone, the oracle wallet calls releasePayment, and the USDT goes to the farmer's wallet." src="docs/assets/funding-light.svg" width="100%">
  </picture>
</p>

The on-chain milestone ID is `keccak256` of the database ID, so the contract and the database refer to the same milestone. Only the oracle wallet on the compute service can release money. If the release call fails, the deposit stays in escrow and the payments page shows a Retry Release button. Contract addresses are in [`src/constants/contracts.js`](src/constants/contracts.js), and the contract source is in [Agri-Pay/smart_contracts](https://github.com/Agri-Pay/smart_contracts).

## Project structure

<details>
<summary><b>Main files in <code>src/</code></b></summary>

| File | What it is |
| --- | --- |
| `App.jsx` | Routes for both roles and the public pages |
| `protected.jsx` | Checks the session and role, and redirects |
| `createfarm.jsx`, `kmlpage.jsx` | Drawing a farm, and importing one from KML |
| `farmdetails.jsx` | The farm page: crop cycle, stages, satellite, IoT, drone, and verification |
| `CropStageSection.jsx` | Growth stage logging with photos |
| `SatelliteImagerySection.jsx`, `sentinelhub.js` | Sentinel Hub imagery and index stats |
| `IoTSensorSection.jsx`, `thingsboard.js` | Sensor readings and charts |
| `DroneImagerySection.jsx`, `droneImageryService.js`, `titiler.js` | Drone uploads, layers, and tiles |
| `computeService.js` | Calls to the compute service (counting and verification) |
| `MilestoneVerificationPanel.jsx` | Verification result for admins |
| `FundMilestoneButton.jsx`, `Web3Context.jsx` | Wallet login and the funding flow |
| `farmpayments.jsx`, `payments.jsx` | Payment pages |
| `PublicFarmInsights.jsx`, `LandingPage.jsx` | Public pages |

</details>

`titiler-local/`, `geoserver-local/`, and `webodm-local/` each have a Docker Compose setup for running that service locally (WebODM stitches raw drone photos into an orthomosaic).

## Run it locally

```bash
npm install
cp .env.example .env    # fill in the values below
npm run dev
```

<details>
<summary><b>Environment variables</b></summary>

| Variable | Needed for |
| --- | --- |
| `VITE_SUPABASE_URL`, `VITE_SUPABASE_ANON_KEY` | Everything (login and data) |
| `VITE_COMPUTE_API_URL` | Drone uploads, plant counting, and verification |
| `VITE_TITILER_URL` | Drone imagery tiles |
| `VITE_AGROMONITORING_API_KEY` | Weather, soil, and NDVI history |
| `VITE_MAPBOX_API_KEY` | Farm thumbnails |
| `VITE_WEB3AUTH_CLIENT_ID` | Wallet login for funding |
| `VITE_ORACLE_URL` | The oracle endpoint on the compute service |
| `VITE_WEBODM_URL`, `VITE_WEBODM_TOKEN` | Optional, for a local WebODM server |
| `VITE_BICONOMY_BUNDLER_URL`, `VITE_BICONOMY_PAYMASTER_URL` | Smart account setup (not used for payments yet) |

</details>

Sentinel Hub credentials are kept in Supabase as Edge Function secrets, not in the frontend. [SENTINEL_SETUP.md](SENTINEL_SETUP.md) explains the setup.

## Limitations

- Payments use mock USDT on the Sepolia testnet, and the contract has not been audited.
- The Supabase schema and Edge Functions are not in this repo, so a fresh copy needs our Supabase project or a rebuilt one.
- The Fund button also appears on milestones that are not verified yet, and the release endpoint does not check verification, so an admin can pay out an unverified milestone.
- When a milestone has no saved report data, the reports page fills in sample values so the layout can be shown.
- Verification ranges exist for wheat only.

## Part of AgriPay

The compute service is in [Agri-Pay/ml-models](https://github.com/Agri-Pay/ml-models) and the escrow contract is in [Agri-Pay/smart_contracts](https://github.com/Agri-Pay/smart_contracts). The [org page](https://github.com/Agri-Pay) has the full picture and the team.
