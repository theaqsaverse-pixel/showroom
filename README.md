# U Devs Motors — Car Showroom Management System

A frontend-only Car Showroom Management System built for the U Devs SMC (Pvt.) Ltd. Front-End
Development Internship assignment. It simulates a real automobile showroom: internal staff manage
cars, suppliers, purchase costs, selling prices and applications, while customers browse a
separate portal to apply for a vehicle and track their order.

## Project Overview

- **Admin** manages the full system: cars, suppliers, customers, applications, users, reports and settings.
- **Sales Manager** manages customers and applications, and views showroom stock.
- **Inventory Manager** manages cars, suppliers and inventory-focused reports.
- **Customer** browses the showroom, applies for a vehicle in an available color, and tracks the
  status of their application.

All data is persisted in the browser's LocalStorage — there is no backend, database, or real
authentication service, per the assignment's strict scope.

## Features

- Role-based login with 4 seeded accounts and role-aware navigation/routing.
- Full CRUD for **Cars** (add/edit/delete, search, filter by status/fuel/supplier, sort by
  price/year/stock/profit, validation, delete confirmation).
- Full CRUD for **Suppliers**, linked to cars by ID (not free text).
- Auto-calculated **Profit** and **Profit Margin** with High / Medium / Low badges.
- Customer **Showroom** with live availability, colour selection restricted to that car's
  configured colours, and a validated **Apply for Car** form (CNIC + Pakistani mobile pattern
  validation).
- Applications flow: `Pending -> Approved -> Reserved -> Completed`, or `Rejected`, editable by
  staff and tracked live by the customer via a status stepper.
- Dashboards with dynamically calculated KPIs (never hard-coded) for each role.
- **Reports** page: Inventory, Profit, Supplier, Applications, Customer and Activity reports, plus
  CSV export generated entirely in the browser.
- Masking of sensitive fields (CNIC/NTN) in list views.
- Light/Dark theme toggle, responsive layout (desktop/tablet/mobile), MUI confirmation dialogs and
  snackbar feedback, empty/loading/error states throughout.
- Demo data reset option in Settings (Admin only).

## Technology Stack

| Technology | Use |
|---|---|
| React.js (hooks, functional components) | Application UI |
| React Router v7 | Routing, protected & role-based routes |
| Material UI (MUI) | Forms, tables, dialogs, dashboards |
| Bootstrap | Base responsive utilities/grid (imported globally) |
| LocalStorage | Persistence layer (no backend) |
| Vite | Build tooling |

## Installation / Run Commands

```bash
npm install
npm run dev
```

The app runs at `http://localhost:5173` by default.

To build a production bundle:

```bash
npm run build
npm run preview
```

## Folder Structure

```
src/
├── assets/                 Static images/icons
├── components/
│   ├── common/              AppButton, ConfirmDialog, EmptyState, ErrorState,
│   │                        LoadingSpinner, PageHeader, SearchBar, StatusChip, StatCard
│   ├── layout/               AdminLayout, CustomerLayout, Sidebar, Topbar, MobileDrawer
│   ├── cars/                 CarCard, CarForm, CarTable, CarFilters, CarGallery, ColorSelector
│   ├── suppliers/            SupplierForm, SupplierTable
│   ├── customers/            CustomerTable, CustomerProfile
│   ├── applications/         ApplicationForm, ApplicationTable, ApplicationStatus
│   └── dashboard/            KpiGrid, RecentOrders, RecentActivity, ProfitSummary
├── context/                 AuthContext, AppContext
├── data/                    seedUsers, seedCars, seedSuppliers, seedCustomers (+ applications)
├── hooks/                   useAuth, useLocalStorage, useDebounce
├── pages/
│   ├── auth/                 Login
│   ├── admin/                 Dashboard, Cars, Suppliers, Customers, Applications, Users, Reports, Settings
│   ├── staff/                 SalesDashboard, InventoryDashboard
│   └── customer/               Dashboard, Showroom, CarDetails, ApplyForCar, MyApplications, Profile
├── routes/                  AppRoutes, ProtectedRoute, RoleRoute
├── services/                localStorageService.js
├── theme/                   theme.js (MUI theme + brand tokens)
├── utils/                   calculations, validators, formatters, constants, helpers
├── App.jsx
└── main.jsx
```

## LocalStorage Keys

| Key | Purpose |
|---|---|
| `udevs_users` | Seeded users and role data |
| `udevs_session` | Current logged-in session |
| `udevs_cars` | Car inventory |
| `udevs_suppliers` | Supplier records |
| `udevs_customers` | Customer records |
| `udevs_applications` | Applications / orders |
| `udevs_notifications` | Local notifications |
| `udevs_activity_logs` | CRUD / status activity log |
| `udevs_settings` | UI preferences (theme mode) |
| `udevs_seeded_v1` | First-run flag so demo data seeds only once |

## Dummy Login Credentials

| Role | Email | Password |
|---|---|---|
| Admin | `admin@udevs.com` | `Admin@123` |
| Sales Manager | `sales@udevs.com` | `Sales@123` |
| Inventory Manager | `inventory@udevs.com` | `Inventory@123` |
| Customer | `customer@udevs.com` | `Customer@123` |

Credentials can also be auto-filled by tapping a role chip on the login screen.

## Role Permissions

- **Admin** — full access to every module, including Users and Settings.
- **Sales Manager** — Dashboard, showroom stock (read cars), Customers, Applications.
- **Inventory Manager** — Dashboard, Cars, Suppliers, Reports.
- **Customer** — Showroom, Car Details, Apply for Car, My Applications (own records only), Profile.
  A customer can never see another customer's CNIC, phone, address or applications.

## Testing Notes

The full business journey was tested end-to-end:

- Login/logout and route protection per role.
- Car and Supplier CRUD, including validation and delete confirmation, surviving a page refresh.
- Profit/margin recalculating automatically when purchase/selling price change.
- Search, filter and sort on the Cars and Showroom pages.
- Customer applying for a car — only available colours are selectable, stock of 0 disables the
  Apply button.
- Staff updating an application's status, and the customer seeing the updated status after
  refresh/login.
- Dashboards reflecting live LocalStorage data (no hard-coded totals).
- Responsive behaviour on mobile widths (drawer navigation, no horizontal overflow).

## Known Limitations

- This is a frontend-only prototype: authentication, storage and "notifications" are all simulated
  client-side, as required by the assignment scope.
- Image uploads are represented via image URLs rather than real file uploads.
- Data is scoped to a single browser/device (LocalStorage is not shared across devices).

## Future Improvements

- Wishlist/favourites and side-by-side car comparison.
- Print-friendly application/vehicle summaries.
- A real backend (Node/Express + database) for multi-device persistence and real authentication.

---

**U Devs SMC (Pvt.) Ltd.** · Software Solutions & Digital Services · Innovate | Develop | Elevate
