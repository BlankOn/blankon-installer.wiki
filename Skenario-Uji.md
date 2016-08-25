# LEGACY BIOS

## MBR

### Easy Mode

#### Clean Install
|  |  |
| -------- | -------- |
| Keadaan diska   | Bebas   |
| Langkah pasang   | Psang dengan opsi clean install  |
| Tautan tiket  |  |
| Ekspektasi  | Pindah ke GPT, /dev/sda1 (BIOS_boot), /dev/sda2 (swap), /dev/sda3 (root) |
| BIFT |  :white_check_mark:  | heck_mark:

| Nomor  jahitan |  Herpiko | (Nama penguji) |
| -------- | -------- | --------- |
| 20150815 |  :white_check_mark:  | | 

#### Partisi kosong
|  |  |
| -------- | -------- |
| Keadaan diska   | Kosong   |
| Langkah pasang   | Pasang pada partisi kosong |
| Tautan tiket  |  |
| Ekspektasi  | /dev/sda1 (extended), /dev/sda5 (swap), /dev/sda6 (root) |
| BIFT |  :white_check_mark: heck_mark:  |

| Nomor  jahitan |  Herpiko | Aftian |
| -------- | -------- | --------- |
| 20150815 |  :white_check_mark:  | :white_check_mark:  | 

#### Pasang ulang BlankOn
|  |  |
| -------- | -------- |
| Keadaan diska   | Sudah terpasang BlankOn dari skenario partisi kosong   |
| Langkah pasang   | Pasang pada partisi root BlankOn |
| Tautan tiket  |  |
| Ekspektasi  | /dev/sda1 (extended), /dev/sda5 (swap), /dev/sda6 (root) |
| BIFT |  :white_check_mark: heck_mark:  |

| Nomor  jahitan |  Herpiko | Aftian |
| -------- | -------- | --------- |
| 20150815 |  :white_check_mark:  |   | 

#### Partisi logical
|  |  |
| -------- | -------- |
| Keadaan diska   | 2 partisi primary dan 1 partisi logical.   |
| Langkah pasang   | Pasang pada partisi logical |
| Tautan tiket  |  |
| Ekspektasi  | /dev/sda1 (primary, data aman), /dev/sda2 (primary, data aman), /dev/sda3 (extended), /dev/sda5 (swap), /dev/sda6 (root) |
| BIFT |  :white_check_mark: heck_mark:  |

| Nomor  jahitan |  Herpiko | Aftian |
| -------- | -------- | --------- |
| 20150815 |  :white_check_mark:  |   | 

#### Pasang bersama Windows 8
|  |  |
| -------- | -------- |
| Keadaan diska   | /dev/sda1 (boot dari Windows 8), /dev/sda2 (windows 8), sisanya free space   |
| Langkah pasang   | Pasang pada freespace |
| Tautan tiket  |  |
| Ekspektasi  | /dev/sda1 (primary, data aman), /dev/sda2 (primary, data aman), /dev/sda3 (extended), /dev/sda5 (swap), /dev/sda6 (root) |
| BIFT |  :x:   Belum dapat diterapkan di `bift` |

| Nomor  jahitan |  Herpiko | Aftian | MHY |
| -------- | -------- | --------- | -----------|
| 20150815 |  :white_check_mark:  | :white_check_mark:   | :white_check_mark: | 

#### Pasang bersama Windows 8.1
|  |  |
| -------- | -------- |
| Keadaan diska   | /dev/sda1 (boot dari Windows 8.1), /dev/sda2 (windows 8.1), sisanya free space   |
| Langkah pasang   | Pasang pada freespace |
| Tautan tiket  |  |
| Ekspektasi  | /dev/sda1 (primary, data aman), /dev/sda2 (primary, data aman), /dev/sda3 (extended), /dev/sda5 (swap), /dev/sda6 (root) |
| BIFT |  :x:   Belum dapat diterapkan di `bift` |

| Nomor  jahitan |  Herpiko | Aftian | MHY |
| -------- | -------- | --------- | -----------|
| 20150815 |  :white_check_mark:  |  |  | 

#### Pasang bersama Windows 10
|  |  |
| -------- | -------- |
| Keadaan diska   | /dev/sda1 (boot dari Windows 10), /dev/sda2 (windows 8.1), sisanya free space   |
| Langkah pasang   | Pasang pada freespace |
| Tautan tiket  |  |
| Ekspektasi  | /dev/sda1 (primary, data aman), /dev/sda2 (primary, data aman), /dev/sda3 (extended), /dev/sda5 (swap), /dev/sda6 (root) |
| BIFT |  :x:   Belum dapat diterapkan di `bift` |

| Nomor  jahitan |  Herpiko | Aftian | MHY |
| -------- | -------- | --------- | -----------|
| 20150815 |  :white_check_mark:  |  |  | 

