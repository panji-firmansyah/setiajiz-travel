---
name: Setiajiz Travel
description: A modern, minimalist, and youth-focused design system for a premium bus travel service.
colors:
  primary: "#111111"
  secondary: "#71717A"
  tertiary: "#D4FF00"
  neutral: "#FFFFFF"
  neutral-subtle: "#F9F9F9"
  inverse: "#27272A"
typography:
  h1:
    fontFamily: "'Outfit', sans-serif"
    fontSize: "2.5rem"
    fontWeight: "700"
    letterSpacing: "-0.02em"
  h2:
    fontFamily: "'Outfit', sans-serif"
    fontSize: "1.75rem"
    fontWeight: "600"
    letterSpacing: "-0.01em"
  body:
    fontFamily: "'Inter', sans-serif"
    fontSize: "1rem"
    fontWeight: "400"
    lineHeight: "1.6"
  label:
    fontFamily: "'Inter', sans-serif"
    fontSize: "0.875rem"
    fontWeight: "600"
rounded:
  sm: "12px"
  md: "24px"
  full: "9999px"
spacing:
  sm: "8px"
  md: "16px"
  lg: "24px"
  xl: "40px"
components:
  button-primary:
    backgroundColor: "{colors.tertiary}"
    textColor: "{colors.primary}"
    rounded: "{rounded.full}"
    padding: "16px 32px"
    typography: "{typography.label}"
  card:
    backgroundColor: "{colors.neutral}"
    rounded: "{rounded.md}"
    padding: "{spacing.lg}"
---

## Overview
**Setiajiz Travel** redefines the bus journey for the modern youth—college students and young professionals. The aesthetic is **simple, minimalist, and highly vibrant**. It strips away the clutter of traditional travel booking sites, ensuring the cognitive load is near zero. The promise is straightforward: *book easily, sleep comfortably, and wake up at your destination.*

The UI leverages a high-contrast palette: clean, airy backgrounds, deep dark text for maximum readability, and a striking **Neon Yellow** accent that screams energy, youth, and modernity.

## Colors
- **Primary (#111111):** Near-black used for primary text and headings to ensure crisp contrast and a premium feel.
- **Secondary (#71717A):** A balanced gray for secondary information, metadata, and subtle text.
- **Tertiary / Accent (#D4FF00):** A vibrant, electric neon-yellow (terinspirasi dari referensi UI modern). Ini adalah warna inti brand yang membedakan Setiajiz dari kompetitor yang kaku. Digunakan khusus untuk tombol aksi (Call to Action), interaksi, dan elemen *highlight*.
- **Neutral (#FFFFFF) & Subtle (#F9F9F9):** Warna dasar kanvas yang bersih dan terang, memberikan ruang (*breathing room*) agar warna *neon yellow* bisa benar-benar *pop-out*.

## Typography
- **Headings (Outfit):** Font geometris tanpa kait (*sans-serif*) yang terasa sangat modern, *tech-forward*, dan muda. Cocok untuk headline promosi dan nilai jual.
- **Body (Inter):** Font yang sangat fungsional dan bersih. Mengutamakan keterbacaan tinggi untuk rincian fasilitas bus, jadwal, dan kebijakan keselamatan.

## Shapes & Spacing
- **Rounded:** Sesuai dengan referensi desain yang modern, kita menggunakan sudut yang sangat membulat. Kartu (*cards*) menggunakan radius `24px` yang lembut, dan tombol menggunakan bentuk pil (`9999px`) agar terasa *friendly* dan tidak kaku (*not like old websites*).
- **Spacing:** Jarak antar elemen dibuat lega (*airy*). Hal ini penting untuk menciptakan kesan minimalis dan berkelas, sehingga pengguna langsung fokus ke tujuan mereka tanpa distraksi.

## Components
- **Primary Button:** Tombol aksi utama. Menggunakan warna latar Neon Yellow (`tertiary`) dengan teks tebal berwarna gelap (`primary`). Bentuknya kapsul/pil.
- **Cards:** Wadah untuk mengelompokkan informasi seperti jadwal bus atau daftar fasilitas. Menggunakan sudut yang lembut dan bayangan/garis batas yang sangat tipis agar membaur indah dengan kanvas minimalis.
