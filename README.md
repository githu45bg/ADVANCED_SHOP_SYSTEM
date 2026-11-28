# Shop Inventory & Point-of-Sale (Java)

> **New in this version:** sign-in with roles, hold/recall sales, partial refunds, write-offs and stock history, purchase orders,
> custom-range reports with CSV/PDF export and cash-up, backups, dark mode, and background atomic saving.
> See [docs/CHANGES.md](docs/CHANGES.md). First start asks you to create the admin account.

**Project 6 — Inventory and Point-of-Sale for a Shop**
Java Group Projects · Fundamentals of Programming / OOP · CAT

A Java application with a **JavaFX graphical interface**, a **Swing graphical interface** and the original console menu that replaces a small shop's manual stock cards. It manages products and suppliers,
receives stock, processes sales at the counter (single item or cart), warns when stock reaches its
reorder level, produces daily / weekly / monthly sales reports, and saves everything to plain text files.

> **Group members:** _add names / admission numbers here_

---

## Features (mapped to the brief)

| Requirement | Where it lives |
|---|---|
| Manage products (name, SKU, category, cost, price, quantity, reorder level) | `model.Product`, `service.Inventory`, menu **1** |
| Receive stock from suppliers and update quantities | `Inventory.receiveStock`, menu **2** |
| Process sales one item at a time or in a cart | `model.Cart`, `service.SalesService`, menu **3** |
| Alert when a product falls below its reorder level | `observer.StockObserver` / `LowStockAlert` |
| Daily, weekly and monthly sales reports | `report.Report`, `DailyReport`, `WeeklyReport`, `MonthlyReport`, menu **4** |
| Persist products, suppliers and sales to text files | `storage.FileStore` → `data/*.txt` |
| **Payment methods and change** - cash with amount received and change due, mobile money (M-Pesa code), card | `model.PaymentMethod`, `model.CheckoutOptions`, `SalesService.checkout`, JavaFX *New sale* |
| **Discounts and VAT** - per-item %, whole-sale % or amount, VAT included in or added to prices | `model.Cart`, `model.SaleItem`, `model.Sale`, `SalesService.quote` |
| **Refunds / voids** - put the stock back, keep an audit trail, exclude from reports | `SalesService.refund`, `Inventory.returnStock`, JavaFX receipt viewer |

## OOP design at a glance

* **Abstract class `Product`** → subclasses **`Perishable`** (expiry date, cannot be sold once expired) and **`NonPerishable`** (warranty months).
* **Abstract class `Party`** → subclasses **`Supplier`** and **`Customer`**.
* **Interface `Report`** → abstract helper `PeriodReport` → **`DailyReport`**, **`WeeklyReport`**, **`MonthlyReport`**.
* **Interface `StockObserver`** (Observer pattern) → `LowStockAlert`; `Inventory` is the subject.
* Custom checked exceptions: `InventoryException`, `ProductNotFoundException`, `InsufficientStockException`.
* Encapsulation (private fields + validation), polymorphism (`getType()`, `describeExtra()`, `isSellable()`, `toRecord()`), and separation of concerns (model / service / storage / ui).

Full explanation and diagrams: [`docs/DESIGN.md`](docs/DESIGN.md).

## Screenshots

| Dashboard | Products |
|---|---|
| ![Dashboard](docs/screenshots/dashboard.png) | ![Products](docs/screenshots/products.png) |
| **New sale** | **Receive stock** |
| ![New sale](docs/screenshots/new-sale.png) | ![Receive stock](docs/screenshots/receive-stock.png) |

More: [Reports](docs/screenshots/reports.png) · [Suppliers](docs/screenshots/suppliers.png) · [Add product dialog](docs/screenshots/add-product-dialog.png) · [Receipt](docs/screenshots/receipt-dialog.png)

### JavaFX version

| Dashboard | New sale |
|---|---|
| ![FX Dashboard](docs/screenshots-fx/dashboard.png) | ![FX New sale](docs/screenshots-fx/new-sale.png) |

More: [Products](docs/screenshots-fx/products.png) · [Receive stock](docs/screenshots-fx/receive-stock.png) · [Suppliers](docs/screenshots-fx/suppliers.png) · [Reports](docs/screenshots-fx/reports.png) · [Add product](docs/screenshots-fx/dialog-add.png) · [Receipt](docs/screenshots-fx/dialog-receipt.png)

## Requirements

* JDK **17 or newer** (`javac -version` to check).
* Console and Swing versions: no other libraries.
* JavaFX version: JavaFX 17+ (JavaFX 21 recommended) - either through **Maven** (it downloads JavaFX for you) or a JavaFX SDK from <https://gluonhq.com/products/javafx/>.

## Build, run, test

**Linux / macOS**
```bash
./build.sh      # compile into ./out
./run-gui.sh    # start the graphical (Swing) version  <-- recommended
./run.sh        # start the console version
./test.sh       # compile, run the unit tests and the headless GUI smoke test
```

**Windows**
```bat
build.bat
run-gui.bat
run.bat
test.bat
```

**JavaFX version**

*Option A - Maven (easiest, also works in IntelliJ via "Open as Maven project"):*
```bash
mvn javafx:run
```

*Option B - JavaFX SDK:*
```bash
export PATH_TO_FX=/path/to/javafx-sdk-21/lib      # Windows: set PATH_TO_FX=C:\javafx-sdk-21\lib
./build-fx.sh                                     # build-fx.bat
./run-fx.sh                                       # run-fx.bat
```

*Option C - IntelliJ without Maven:* File > Project Structure > Libraries > add the JavaFX SDK `lib` folder, then Run > Edit Configurations > VM options:
`--module-path "C:\javafx-sdk-21\lib" --add-modules javafx.controls`, and run **`com.shop.fx.FxLauncher`** (run `FxLauncher`, not `FxApp`).

> The normal `build.sh`/`build.bat` skip the JavaFX package, so the console and Swing versions still compile with just a JDK.

**Manually (or from IntelliJ: run the `main` method of the class shown)**
```bash
mkdir out
javac -d out $(find src -name "*.java")
java -cp out com.shop.gui.ShopApp        # Swing GUI (optional arg: data folder)
java -cp out com.shop.ui.Main            # console (optional arg: data folder)
java -cp out com.shop.ShopTests
```

Both versions share the same services and the same `data/*.txt` files, so you can switch between them freely.

On the first run (no saved files) the program loads a few sample products and suppliers so you can try it immediately.

## Using the graphical versions (JavaFX and Swing)

Both graphical versions have the same layout and features: a dark sidebar and six pages:

| Page | What you do there |
|---|---|
| **Dashboard** | See product count, low-stock count, today's sales and revenue, items to re-order and recent sales. |
| **Products** | Search, add, edit (price, name, category, reorder level, expiry/warranty) and delete products. Amber rows are low on stock. |
| **New sale** | Double-click products (or select + *Add to cart*), set the quantity, optionally type a customer name. Add an item discount, a whole-sale discount and VAT if needed, choose how the customer pays (see below), then *Complete sale*. A receipt opens (printable). *(JavaFX version; the Swing version still sells for exact cash.)* |
| **Receive stock** | Pick a product, an optional supplier and the units delivered, then *Add to stock*. |
| **Suppliers** | View suppliers and add new ones. |
| **Reports** | Choose Daily / Weekly / Monthly and a date; see totals, the list of sales and the text summary (with discounts, VAT, a cash / M-Pesa / card breakdown and refunds). Double-click a sale to open its receipt and refund it. |

Extras: type a SKU in the sale page's search box and press **Enter** to add it instantly (handy with a barcode scanner); double-click a sale on the Reports page to see its receipt again.

### Payments, discounts, VAT and refunds (JavaFX version)

* **Cash** - type the amount received; *Change due* updates as you type (*Short by ...* if it is not enough). Leave it blank for an exact payment. *Exact* fills in the total.
* **Mobile Money (M-Pesa)** - type the transaction code from the confirmation SMS (letters and digits, 6-20 characters). A code that was already used on another sale is rejected.
* **Card** - an approval code is optional.
* **Item discount** - select a cart line, type a percentage and press *Set item discount*.
* **Whole-sale discount** - a percentage or a fixed amount taken off the whole sale. It cannot be more than the sale value.
* **VAT** - tick *Apply VAT* and set the rate (16% is pre-filled). *Included in prices* only shows how much VAT is inside the total; *Added on top* increases the total.
* **Refund / void** - open a sale from **Reports** or the **Dashboard** (double-click), press *Refund / void sale*, give a reason and choose whether the items go back into stock. The sale is kept, marked *Refunded*, greyed out, and no longer counted in revenue, profit or the dashboard. A sale can only be refunded once.

After a sale that takes a product to its reorder level, a *Low stock* message lists what to re-order.
Every change is saved straight away to `data/*.txt`.

## Using the console version

```
1) Products   2) Receive stock   3) New sale   4) Reports
5) Suppliers  6) Low-stock list   0) Save & exit
```

Short version:

1. **Products** → list / search / add / change price / remove.
2. **Receive stock** → enter SKU, optional supplier ID, units delivered.
3. **New sale** → enter SKU + quantity repeatedly (blank SKU = done, `x` = cancel), then customer name (blank = walk-in). A receipt is printed.
4. **Reports** → daily / weekly (Mon–Sun) / monthly for any date.

Step-by-step guide: [`docs/USER_GUIDE.md`](docs/USER_GUIDE.md).

## Data files

Stored in the data folder (default `data/`) as pipe-delimited text, one record per line:
`products.txt`, `suppliers.txt`, `sales.txt`. Data is saved after every change and on exit.
Format details: [`docs/DATA_FORMAT.md`](docs/DATA_FORMAT.md).

## Project layout

```
shop-pos/
├── README.md
├── pom.xml                          Maven (mainly for the JavaFX dependency)
├── build.sh / run.sh / run-gui.sh / test.sh            console + Swing  (.bat versions for Windows)
├── build-fx.sh / run-fx.sh / test-fx.sh                JavaFX           (.bat versions for Windows)
├── data/                            saved text files appear here
├── docs/
│   ├── DESIGN.md                    class diagram + OOP explanation
│   ├── USER_GUIDE.md                walkthrough with example session
│   ├── DATA_FORMAT.md               file formats
│   ├── screenshots/                 Swing screenshots
│   ├── screenshots-fx/              JavaFX screenshots
│   └── api/                         generated Javadoc (open api/index.html)
└── src/
    ├── main/java/com/shop/
    │   ├── model/       Product, Perishable, NonPerishable, Party, Supplier, Customer, Cart, Sale, SaleItem,
    │   │                PaymentMethod, CheckoutOptions, SaleStatus
    │   ├── service/     Inventory, SalesService
    │   ├── observer/    StockObserver, LowStockAlert
    │   ├── report/      Report, PeriodReport, DailyReport, WeeklyReport, MonthlyReport
    │   ├── storage/     FileStore
    │   ├── gui/         Swing version: ShopApp (entry), MainFrame, ShopRoot, one panel per page, dialogs, Theme
    │   ├── fx/          JavaFX version: FxLauncher (entry), FxApp, ShopShell, one Page class per screen, FxStyles (CSS)
    │   ├── exception/   InventoryException, ProductNotFoundException, InsufficientStockException
    │   └── ui/          Main (console menu), SampleData
    └── test/java/com/shop/
        ├── ShopTests.java               27 unit tests (logic, payments, discounts, VAT, refunds, files)
        ├── gui/GuiSmokeTest.java        headless Swing test (+ optional screenshots)
        ├── fx/FxFlowTest.java           JavaFX functional test (needs JavaFX + display)
        └── fx/FxPaymentFlowTest.java    JavaFX test of cash/M-Pesa checkout, discount, VAT and refund
```

## Testing

`GuiSmokeTest` builds every GUI page without opening a window, runs sales through the services and checks the pages refresh and the files are saved (`java -Djava.awt.headless=true -cp out com.shop.gui.GuiSmokeTest [screenshot-folder]`).

`ShopTests` is a small dependency-free runner (27 tests) covering validation, stock receiving, cart sales,
all-or-nothing checkout, expired products, the low-stock observer, file persistence round-trip,
daily/weekly/monthly report filtering, and the payment, discount, VAT and refund rules. Expected result: `Results: 27 passed, 0 failed`.

## Design decisions and limitations

* **Money is stored as `double`** to keep the code simple for a teaching project. A production system would use `BigDecimal` or integer cents.
* **Low-stock alerts fire when a sale newly reaches the reorder level** (quantity ≤ reorder level), not on every sale afterwards. The *Low-stock list* menu option always shows everything currently low.
* **Checkout is all-or-nothing**: every line is validated before any stock is deducted.
* Sale lines copy price and cost at sale time, so changing a price later never alters past reports.
* The `|`, `~` and `;` characters are replaced in names so they cannot corrupt the text files.
* Single user, single process — no locking of data files.
* **Payments, discounts, VAT and refunds are driven from the JavaFX screens.** The Swing and console versions still sell for exact cash with no discount or VAT, but they read and show every new field correctly and leave refunded sales out of their totals.
* Refunds are **whole-sale** (no partial refund of single lines yet) and are counted on the day of the *original* sale in the reports. There is no manager PIN: anyone using the program can refund.
* Mobile-money payments are **recorded by the cashier from the SMS**; the program does not talk to M-Pesa and cannot confirm that the money arrived.
* The Swing version uses only the JDK (Nimbus look and feel, custom-painted flat buttons). The JavaFX version needs the JavaFX libraries and is styled with one CSS stylesheet embedded in `FxStyles.java` (written to a temp file at start-up, so there is no resource file to lose).
* JavaFX was tested on OpenJFX 11 with Java 21 on Linux; the code uses only long-standing JavaFX APIs and the Maven file targets JavaFX 21. The `pom.xml` itself could not be run in the build environment (no access to Maven Central), so check `mvn javafx:run` on your machine.
* In both GUIs, a product's SKU, type and quantity cannot be edited directly: use *Receive stock* to add units.

## Possible extensions

Product edit screen for all fields, stock-receipt history file, customer records file, discounts/tax, CSV export of reports, JavaFX version, barcode scanner input.
