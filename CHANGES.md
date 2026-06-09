# mjs — Customizations Changelog

This document tracks every change made on top of the upstream UltimatePOS source so that
when the script is updated to a newer version, the same modifications can be re-applied
without forgetting anything. Every block of changed code in source files is wrapped with
`CUSTOM ... /CUSTOM` markers (Blade comments `{{-- CUSTOM --}}` or PHP/JS comments
`/* CUSTOM */`) so you can locate them quickly with a single grep:

```bash
grep -rn "CUSTOM" app resources public
```

---

## 1. Add "Delivery Date" to the Sale page

Adds a Delivery Date field to the sale create/edit forms (both the "Direct Sale" form
and the POS form) right next to the existing Sale Date field, persists it in the
`transactions.delivery_date` column, and prints it on every invoice template.

### 1.1 Database

- Column: `transactions.delivery_date` (datetime, nullable)
- The column already exists upstream via migration
  `database/migrations/2022_05_10_055307_add_delivery_date_column_to_transactions_table.php`,
  so no new migration was required.
- Make sure `php artisan migrate` has been run so the column is present in your DB.

### 1.2 Backend — Controllers & Utils

**`app/Http/Controllers/SellController.php`** (around the `edit()` method, after the
`transaction_date` formatting line):

- Pre-format `$transaction->delivery_date` with `format_date` so the value rendered in
  the edit form matches the business's configured date/time format.

**`app/Http/Controllers/SellPosController.php`** (in `store()` and `update()`):

- After the `transaction_date` is converted with `uf_date()`, also convert
  `delivery_date` (if posted) with `uf_date()` and put it into `$input['delivery_date']`
  so the util layer can persist it.

**`app/Utils/TransactionUtil.php`**:

1. `createSellTransaction()` — adds `'delivery_date' => ! empty($input['delivery_date'])
   ? $input['delivery_date'] : null` to the `Transaction::create([...])` array (just
   after `transaction_date`).
2. `updateSellTransaction()` — after the `transaction_date` update branch, adds a
   branch that writes `delivery_date` into the `$update_date` array whenever the key
   exists in `$input` (so clearing the field also nulls the DB column).
3. `getReceiptDetails()` — populates `$output['delivery_date_label']` (from
   `lang_v1.delivery_date`) and `$output['delivery_date']` formatted with the invoice
   layout's `date_time_format` (falling back to the business date format), so all
   receipt blades can read `$receipt_details->delivery_date`.

### 1.3 Frontend — Sale forms

**`resources/views/sell/create.blade.php`**:

- New `<div>` block immediately after the `transaction_date` block, using the same
  Bootstrap column class (`col-sm-3` / `col-sm-4` depending on commission agent), the
  same `input-group` with calendar icon, and label `lang_v1.delivery_date`.
- The field is **not** marked `required` — delivery date is optional.
- In the page-level `<script>` block (next to where `.paid_on` is initialized), added a
  `#delivery_date` datetimepicker init that matches the `#transaction_date` one
  (`format: moment_date_format + ' ' + moment_time_format`, `ignoreReadonly: true`).

**`resources/views/sell/edit.blade.php`**:

- Same `<div>` block added right after the `transaction_date` block.
- Field is prefilled with `$transaction->delivery_date` (which was pre-formatted in
  `SellController::edit()` — see 1.2).
- Same datetimepicker init added in the page-level `<script>` block right after the
  `.paid_on` initializer.

### 1.4 Frontend — POS forms

**`resources/views/sale_pos/partials/pos_form.blade.php`** and
**`resources/views/sale_pos/partials/pos_form_edit.blade.php`**:

- New `<div class="col-md-4 col-sm-6">` block immediately after the
  `enable_transaction_date` block, with a calendar input-group and `id="delivery_date"`.
- The edit variant prefills the field with `@format_datetime($transaction->delivery_date)`.

**`public/js/pos.js`**:

1. Right after the existing `$('#transaction_date').datetimepicker({...})` call, added
   the same call for `#delivery_date`.
2. In the form-reset block (where `#transaction_date` is reset with
   `.data("DateTimePicker").date(moment())`), added a guarded call to clear
   `#delivery_date` so it starts blank on the next sale.

### 1.5 Frontend — Receipts / invoices

All receipt blades render the delivery date conditionally
(`@if(!empty($receipt_details->delivery_date))`) using
`$receipt_details->delivery_date_label` and `$receipt_details->delivery_date`. Files
modified, each with a `CUSTOM ... /CUSTOM` marker block placed immediately after the
existing `date_label / invoice_date` block:

- `resources/views/sale_pos/receipts/classic.blade.php`
- `resources/views/sale_pos/receipts/elegant.blade.php`
- `resources/views/sale_pos/receipts/elegant_modified.blade.php`
- `resources/views/sale_pos/receipts/detailed.blade.php`
- `resources/views/sale_pos/receipts/columnize-taxes.blade.php`
- `resources/views/sale_pos/receipts/slim.blade.php`
- `resources/views/sale_pos/receipts/slim2.blade.php`
- `resources/views/sale_pos/receipts/packing_slip.blade.php`
- `resources/views/sale_pos/receipts/delivery_note.blade.php`

**Not modified** (different table-based layout — re-apply only if you actively use this
template): `resources/views/sale_pos/receipts/english-arabic.blade.php`.

**`resources/views/sale_pos/show.blade.php`** also displays the delivery date on the
on-screen sale-details modal next to the existing transaction date.

### 1.6 Language strings

Uses the existing key already shipped upstream:

- `lang/en/lang_v1.php` → `'delivery_date' => 'Delivery date'` (no change required).

---

## How to re-apply these changes after a script upgrade

1. Back up the working directory and the database first.
2. Pull the new UltimatePOS release.
3. Run `grep -rn "CUSTOM" app resources public` against this repo (in a git diff or a
   second clone) to see every block that needs to be carried over.
4. Re-apply each section above by editing the corresponding file in the new release.
   The markers are always paired (`CUSTOM ... /CUSTOM`) so it's easy to copy each block
   verbatim.
5. Run `php artisan migrate` to ensure the `delivery_date` column exists.
6. Clear caches: `php artisan view:clear && php artisan config:clear`.
7. Hard-refresh the browser so the new `public/js/pos.js` is loaded.

## Quick verification checklist

- [ ] `/sells/create` shows a Delivery Date field next to Sale Date with the same date
      picker.
- [ ] Submitting a sale persists the delivery date in `transactions.delivery_date`.
- [ ] `/sells/{id}/edit` prefills the field correctly.
- [ ] Clearing the field in edit mode nulls the DB column.
- [ ] The POS page (`/pos/create`) shows a Delivery Date input.
- [ ] Printing an invoice shows the Delivery Date line under the Sale Date.
