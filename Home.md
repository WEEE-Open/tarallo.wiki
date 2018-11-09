# T.A.R.A.L.L.O. APIv1

## Introduction
The T.A.R.A.L.L.O. inventory system comes with a fancy API that lets you obtain and update information about the items, add and delete items via HTTP requests.  
The API uses JSON format for gathering requests contents and for giving responses.  

## Index
1. [Managing the session](https://github.com/WEEE-Open/tarallo/wiki#1-managing-the-session)  
1.1 [Checking the session status](https://github.com/WEEE-Open/tarallo/wiki#11-checking-the-session-status)  
1.2 [Login](https://github.com/WEEE-Open/tarallo/wiki#12-login)  
1.3 [Logout](https://github.com/WEEE-Open/tarallo/wiki#13-logout)  
2. [Finding an Item](https://github.com/WEEE-Open/tarallo/wiki#2-finding-an-item)  
2.1 [Using the Item code](https://github.com/WEEE-Open/tarallo/wiki#21-using-the-item-code)  
2.2 [Finding an Item location](https://github.com/WEEE-Open/tarallo/wiki#22-finding-an-item-location)
3. [Adding a new Item](https://github.com/WEEE-Open/tarallo/wiki/3.-Adding-a-new-Item)  
3.1 [Validation and "fixup"](https://github.com/WEEE-Open/tarallo/wiki/3.-Adding-a-new-Item#31-validation-and-fixup)

## 1. Managing the session
### 1.1 Checking the session status
Do a GET request to `/v1/session`.  
In case of session expired or user not authenticated the response will look like this:  
```json
{
  "status": "error",
  "message": "Not authenticated or session expired",
  "code": "AUTH401",
  "data": {
    "notes": "Try POSTing to /session"
  }
}
```
If the session is valid the response will look like this:  
```json
{
  "status": "success",
  "data": {
    "username": "John Doe"
  }
}
```

Response codes:  
`200` - The user is authenticated (valid session)  
`403` - The user is not authenticated or session has expired  

### 1.2 Login
Do a POST request to `/v1/session`.  
In the request headers place this JSON:  
```json
{
  "username": "John Doe",
  "password": "knockknock"
}
```
In case of successful login, the API will provide you with a cookie that you must use to authenticate any further request.  

Response codes:  
`204` - Login successful  
`400` - Wrong username or password  

### 1.3 Logout
Do a DELETE request to `/v1/session`.  
You must use the session cookie to authenticate this request.  

Response codes:  
`204` - Logout successful  
`403` - The user is not authenticated or session has expired  

## 2. Finding an Item
### 2.1 Using the Item code
Do a GET request to `/v1/items/CODE`, where CODE is the Item code.  
You must use the session cookie to authenticate this request.  
If the Item exists in the database, the response will look like this:  
```json
{
  "status": "success",
  "data": {
    "code": "95",
    "features": {
      "brand": "HP",
      "model": "Compaq nc6000 (PD468AA#ABZ)",
      "motherboard-form-factor": "proprietary-laptop",
      "notes": "Supporta PXE (attivare in BIOS > security, F12 per usarlo), A61 adatto. No PAE, usare \"forcepae\" e parte. Scheda wifi rilevata ma è disattivata e non trova reti, capire perché. La batteria dura 38 min. Lettore di schede SD.",
      "os-license-code": "TH1S-1SN0T-AV4L-1DPR-0DUC-TK3Y",
      "os-license-version": "Windows XP Professional",
      "power-connector": "barrel",
      "psu-ampere": 3.5,
      "psu-volt": 18.5,
      "sn": "CNU666D24G",
      "software": "Xubuntu 18.04 LTS",
      "type": "case",
      "working": "yes"
    },
    "contents": [
      {
        "code": "B117",
        "features": {
          "brand": "HP",
          "ethernet-ports-1000m-n": 1,
          "ide-ports-n": 1,
          "integrated-graphics-brand": "ATI",
          "integrated-graphics-model": "Mobility Radeon 9600/9700",
          "key-bios-setup": "F10",
          "mac": "c0:ff:ee:b3:33:3f",
          "mini-jack-ports-n": 2,
          "mini-pci-sockets-n": 1,
          "model": "0890h",
          "motherboard-form-factor": "proprietary-laptop",
          "owner": "DISAT",
          "parallel-ports-n": 1,
          "ram-form-factor": "sodimm",
          "ram-type": "ddr",
          "rj11-ports-n": 1,
          "s-video-ports-n": 1,
          "serial-ports-n": 1,
          "type": "motherboard",
          "vga-ports-n": 1,
          "working": "yes"
        },
        "contents": [
          {
            "code": "C122",
            "features": {
              "brand": "Intel",
              "core-n": 1,
              "frequency-hertz": 1700000000,
              "model": "Pentium M 1.70 GHz",
              "owner": "DISAT",
              "type": "cpu",
              "variant": "17",
              "working": "yes"
            }
          },
          {
            "code": "R101",
            "features": {
              "brand": "Nanya",
              "capacity-byte": 536870912,
              "frequency-hertz": 167000000,
              "model": "NT512D64SH8A0FM-6K",
              "owner": "DISAT",
              "ram-form-factor": "sodimm",
              "ram-type": "ddr",
              "type": "ram",
              "working": "yes"
            }
          },
          {
            "code": "W5",
            "features": {
              "brand": "HP",
              "brand-manufacturer": "Intel",
              "mac": "00:0e:35:7d:33:b0",
              "mini-pci-sockets-n": 1,
              "model": "PRO/Wireless 2200BG",
              "sn": "CNX7373ASD",
              "type": "wifi-card"
            }
          }
        ]
      },
      {
        "code": "HDD197",
        "features": {
          "brand": "Hitachi",
          "capacity-decibyte": 40000000000,
          "hdd-odd-form-factor": "2.5-9.5mm",
          "mini-ide-ports-n": 1,
          "model": "MK4026GAX",
          "owner": "DISAT",
          "smart-data": "ok",
          "sn": "X1HF4444T",
          "spin-rate-rpm": 5400,
          "type": "hdd",
          "working": "yes"
        }
      },
      {
        "code": "ODD138",
        "features": {
          "brand": "HL-DT-ST",
          "color": "black",
          "hdd-odd-form-factor": "laptop-odd-9.5mm",
          "jae-ports-n": 1,
          "model": "RW/DVD GCC-4243N",
          "notes": "Scrive i CD ma i DVD li legge solo solo... 💿",
          "odd-type": "dvd-r",
          "owner": "DISAT",
          "type": "odd"
        }
      }
    ],
    "location": [
      "Polito",
      "LabFis4",
      "ArmadioL"
    ]
  }
}
```

Response codes:  
`200` - Item found  
`404` - Item not found  
`403` - The user is not authenticated or session has expired  

### 2.2 Finding an Item location
See [2.1](https://github.com/WEEE-Open/tarallo/wiki#21-using-the-item-code).  
The response contains the location of the Item as well.  

## 3. Adding a new Item

Do a POST request to `/v1/items`, ora a PUT to `/v1/items/CODE`
if you want to manually assign a code. If some items don't have a code,
the server will try to generate one for each item.

You must use the session cookie to authenticate this request.  
The request body should look like this:  
```JSON
{
  "parent": "SomeLocation",
  "features": {
    "brand": "Dill",
    "model": "XP-S92",
    "type": "case"
  },
  "contents": []
}
```

It's also possible to add a tree of items. In that case, if you want to
specify a code for inner items, you should use the `"code"` parameter.  
The "code" parameter is not allowed for outer items.

```JSON
{
  "parent": "SomeLocation",
  "features": {
    "model": "XP-S92",
    "brand": "Dill",
    "type": "case"
  },
  "contents": [
    {
      "features": {
        "type": "motherboard",
        "brand": "Dell",
        "model": "F00-B4R"
      },
      "contents": [
        {
          "features": {
            "type": "cpu",
            "brand": "Intel",
            "model": "Core 3 Trio E3800",
            "frequency-hertz": "2800000000"
          },
          "contents": []
        }
      ]
    },
    {
      "code": "ASD",
      "features": {
        "type": "psu",
        "brand": "Gamma Electronics",
        "model": "ASD-400W"
      },
      "contents": []
    }
  ]
}
```

Responses contain the item code as the only data:

```JSON
{"status":"success","data":"PC42"}
```

or you may use the `?loopback` parameter to request a
copy of the entire item, e.g. do a `POST /v1/items?loopback`
ora a `PUT /v1/items/CODE?loopback`.

In any case, the response contains a `Location:` header with
the URL of the newly added item, e.g.:

```HTTP
Location: /v1/items/PC42
```

Response codes:  
`201` - Item created  
`400` - Bad request (malformed JSON, validation failed, location does not exist, etc...)  
`403` - The user is not authenticated or session has expired  
`404` - Item code contains invalid characters. Yes this is a bug and will be fixed someday  

### 3.1 Validation and "fixup"

All items go through a two-step validation process, that
takes into account their features and their location:

- Fixup: try to move misplaced items to their correct location
- Validation: check that no impossible placements are still there,
accept or reject the entire request accordingly

For instance, fixup moves RAM modules from a case to the motherboard
contained inside it. If the motherboard could not be found or the fixup
could not be applied, the request still goes through to the next phase.

Validation checks that RAM and motherboards have the same socket,
and does the same for CPUs and motherboards, and prevents impossible
placements like a CPU inside a HDD, and the like.
If any validation step fails, the entire request is rejected.

This is done both for newly added items, and for "move" operations.  
The `src/ItemLocationValidator.php` file contains the code that does
all these checks.

Both validation and fixup can be disabled on a per-request basis, with
a parameter which will not be named since you shouldn't use it: if you
really (and desperately) need it, check `APIv1/Controller.php`.