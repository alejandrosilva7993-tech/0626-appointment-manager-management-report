# Appointment Management Report — Prototype

Static HTML prototype for **Reports > Appointment management report** (client role).

## Stack

- HTML + CSS (PrimeNG `lara-light-blue` tokens)
- PrimeIcons
- Flatpickr (date pickers)
- Vanilla JavaScript + mock data

## Run locally

**Important:** Do not open files via `file://`. Use the local server:

```bash
cd ~/Documents/0626-appointment\ manager-management\ report
chmod +x start.sh start.command
./start.sh
```

Or double-click `start.command` on macOS.

**URL:** http://localhost:8082/appointment-management-report.html  
**Port:** 8082

## Files

| File | Description |
|------|-------------|
| `appointment-management-report.html` | Main report screen |
| `colores-estados-citas.html` | Status color reference |
| `index.html` | Redirect to main screen |
| `start.sh` / `start.command` | Local HTTP server |

## Criteria

| Field | Rule |
|-------|------|
| **Customer*** | Multiselect; Active customers only; **≥ 1 required** |
| **Start Date*** | `m/d/Y`; max = today |
| **End Date*** | min = start; max = min(start + 31 days, today) |
| **Search** | Enabled when all criteria valid |

## Mock scenarios

| Scenario | How to test | Expected result |
|----------|-------------|-----------------|
| **Full data** | Customer: Fast Cargo SA + Southern Shipping; Start: 6/1/2026; End: 6/15/2026 | Table with multiple rows |
| **Incidents (1)** | Find APT-2026-00201; click **1** in Incidences | Modal with single incident + photo download |
| **Incidents (2+)** | Find APT-2026-00142; click **2** in Incidences | Modal with carousel 1/2, prev/next |
| **Reason visible** | Rows APT-2026-00172 or APT-2026-00255 (Rejected) | Reason column shows text |
| **MSG047** | Customer: North Freight only; Start: 6/1/2026; End: 6/30/2026 | "No results found" panel; no export |
| **Validation — customer** | Deselect all customers | Search disabled; "Customer is required." |
| **Validation — range** | Start: 6/1/2026; End: 8/1/2026 | "Maximum range allowed is 31 days." |

## Export

**Export to Excel** is UI-only (enabled when results exist). No file is generated.

## MSG047

```
No results found

No information was found for the entered criteria.

Please try again.
```

## Design references

- Multiselect / table: `0626-appointment-manager-report-system`
- Loader / MSG047 / header: `0626-appointment manager-report-appointment by customer`
- Incidents modal: `0526-Appointment manager - travel incidents appointments`
