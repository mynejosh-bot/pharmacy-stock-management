# Pharmacy stock management system (case study)

A stock, sales and invoicing system I built and maintain for a pharmacy business in the
Democratic Republic of Congo. It has been in daily production use since May 2026.

> **The source code is private.** This is a live client system holding real stock, sales and
> customer records, so the code and data stay closed. This page describes what it does and
> the engineering decisions behind it. I'm happy to walk through the code in an interview.

## The problem

The pharmacy tracked stock in spreadsheets. That meant no warning before a medicine ran out
or expired, invoices written by hand, and prices quoted in two currencies (Congolese francs
and US dollars) with mistakes in the conversion. Several staff needed access, but not all of
them should see costs and margins.

## What it does

- **Inventory** with batch/lot numbers, expiry dates, supplier, minimum stock levels and
  low-stock alerts
- **CSV import** of the existing spreadsheet, with upsert so re-importing updates rather
  than duplicates
- **Cart, quotes and invoices**: build a sale, save it as a quote (*devis*) or turn it into
  a printable invoice; reopen and edit invoices later
- **Two currencies** (FC and USD) with stored prices that never drift from rounding
- **Analytics**: revenue over time, top 5 products by revenue and by units
- **Customers (CRM)**, **stock requests** for medicines customers ask for that aren't in
  stock, and **purchase orders**
- **Public storefront** page so customers can see what's available
- **Team workspaces**: the owner invites staff with a link and sets per-member permissions

## Stack

React · Supabase (Postgres, Auth, Row Level Security, Edge Functions) · Vercel

## Engineering decisions

**Multi-tenant by workspace, enforced in the database.** Every table carries a
`workspace_id`, and Postgres Row Level Security policies decide what each member can read
or change. The rules live in the database, not only in the UI, so a bug in the front end
can't leak another workspace's data or a hidden cost price.

**Money stored as integers in francs.** Prices were first stored as decimals and converted
on the fly, which produced rounding drift on invoices. I migrated them to integer FC values
and convert to USD only for display.

**Invite links instead of email magic links.** Supabase's built-in email sending was
unreliable for invites, so I replaced magic links with a shareable invite link handled by
a Supabase Edge Function. Invitees set their own password on first sign-in.

**A CSV parser that handles real spreadsheets.** The pharmacy's export had quoted fields
with commas inside product names, which broke a naive `split(',')`. I wrote a proper
quoted-field parser.

## Problems I hit and fixed

- An inventory that appeared empty for invited staff, caused by rows written under the
  wrong workspace. Fixed with a backfill migration and by hardening how `workspace_id` is
  set on every write.
- A foreign-key violation when a synthetic placeholder workspace was used before the real
  one existed. Fixed by guarding writes until the real workspace is resolved.
- A storefront showing zero products after the permissions change, caused by an RLS policy
  that was too strict for anonymous visitors. Fixed with a dedicated read-only policy.

## Status

In production, deployed on Vercel and updated on request (latest: batch numbers, pending
quotes, adding medicines straight from a quote).
