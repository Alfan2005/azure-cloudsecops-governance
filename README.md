# 01 — Azure CloudSecOps: Cloud Governance & Security Posture

Implementasi kontrol tata kelola keamanan *cloud*, pembatasan hak akses berbasis peran (*RBAC*), segmentasi jaringan, serta verifikasi *audit logging* pada lingkungan Microsoft Azure.

## Arsitektur Keamanan

~~~mermaid
flowchart TD
    Admin[CloudSecOps Engineer] -->|RBAC Least Privilege| Sub[Azure Subscription & Resource Group]
    Sub --> Pol[Azure Policy & Governance Baseline]
    Sub --> VNet[Virtual Network & Subnet]
    VNet --> NSG[Network Security Group - Firewall Rules]
    NSG --> VM[Hardened Cloud Workload]
    Sub --> Logs[Azure Activity & Diagnostic Logs]
    Logs --> Audit[Security Assessment & Compliance Verification]
~~~

## Ringkasan Security Assessment
* **Temuan Awal:** Risiko akses administratif berlebih dan eksposur port jaringan tanpa pembatasan granular.
* **Kontrol & Remediasi:** Penerapan prinsip *least-privilege* pada IAM/RBAC, pengetatan aturan *inbound/outbound* pada Network Security Group (NSG), serta aktivasi *audit logging* untuk visibilitas perubahan konfigurasi.
* **Bukti Teknis:** Tersimpan pada folder tangkapan layar konfigurasi portal Azure, kebijakan akses, log audit, dan hasil uji keamanan.

## Video Demo
* `[Tautan Video Demo Proyek 01 — Tambahkan URL YouTube Unlisted / Google Drive]`
