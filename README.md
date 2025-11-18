# Jarkom-Modul-4-2025-17

## A. Raw Data for Routes

### 1. WAN Link

| Router 1 | Router 2 | Host Needed | Block Size | Prefix | Subnet Mask     |
| -------- | -------- | ----------- | ---------- | ------ | --------------- |
| Amonsul  | Fornost  | 2           | 4          | /30    | 255.255.255.252 |
| Amonsul  | Eregion  | 2           | 4          | /30    | 255.255.255.252 |
| Eregion  | Numenor  | 2           | 4          | /30    | 255.255.255.252 |
| Numenor  | Gudur    | 2           | 4          | /30    | 255.255.255.252 |
| Numenor  | Mordor   | 2           | 4          | /30    | 255.255.255.252 |
| Mordor   | Erain    | 2           | 4          | /30    | 255.255.255.252 |
| Amonsul  | Minastir | 2           | 4          | /30    | 255.255.255.252 |
| Minastir | Amroth   | 2           | 4          | /30    | 255.255.255.252 |
| Minastir | Anor     | 2           | 4          | /30    | 255.255.255.252 |

### 2. Raw Networks & Switches

| Subnet | Rute                                            | Jumlah IP | Netmask |
| ------ | ----------------------------------------------- | --------- | ------- |
| C1     | Numenor > Switch7 > (Arthedain, Mirdain)        | 874       | /22     |
| C2     | Anor > Switch1 > (Silmarils, Beacon)            | 660       | /22     |
| C3     | Erain > Switch9 > (Melkor, Khazad)              | 502       | /23     |
| C4     | Erain > Switch8 > (Balrog, Gothmog, Thranduil)  | 469       | /23     |
| C5     | Valinor > Switch4 > (Shadow, Anarion, Lindon)   | 298       | /23     |
| C6     | Eregion > Switch12 > (Mirkwood, Morgul)         | 125       | /25     |
| C7     | Gudur > Switch11 > (Palantir, Edhil)            | 119       | /25     |
| C8     | Morgoth > Switch2 > (Erendis, Elrond)           | 61        | /26     |
| C9     | Valmar > Switch6 > (Imrahil, Utumno, Gwaith)    | 33        | /26     |
| C10    | Valmar > Switch5 > (Doriath, Arnor)             | 27        | /27     |
| C11    | Gudur > Switch10 > (IronCrown, Grond, Hobbiton) | 13        | /28     |
| C12    | Throne > Erebor                                 | 2         | /29     |
| B1     | (Fornost, Valinor, Valmar) > Switch3            | 3         | /29     |
| B2     | (Amroth, Morgoth, Throne) > Switch0             | 3         | /29     |
| A1     | Amonsul > Fornost                               | 2         | /30     |
| A2     | Amonsul > Eregion                               | 2         | /30     |
| A3     | Amonsul > Minastir                              | 2         | /30     |
| A4     | Eregion > Numenor                               | 2         | /30     |
| A5     | Numenor > Guldur                                | 2         | /30     |
| A6     | Numenor > Mordor                                | 2         | /30     |
| A7     | Mordor > Erain                                  | 2         | /30     |
| A8     | Minastir > Amroth                               | 2         | /30     |
| A9     | Minastir > Anor                                 | 2         | /30     |
| Total  |                                                 | 3207      | /20     |

## B. Main Routes

| Subnet | Rute                                            | Jumlah IP | Netmask |
| ------ | ----------------------------------------------- | --------- | ------- |
| C1     | Numenor > Switch7 > (Arthedain, Mirdain)        | 874       | /22     |
| C2     | Anor > Switch1 > (Silmarils, Beacon)            | 660       | /22     |
| C3     | Erain > Switch9 > (Melkor, Khazad)              | 502       | /23     |
| C4     | Erain > Switch8 > (Balrog, Gothmog, Thranduil)  | 469       | /23     |
| C5     | Valinor > Switch4 > (Shadow, Anarion, Lindon)   | 298       | /23     |
| C6     | Eregion > Switch12 > (Mirkwood, Morgul)         | 125       | /25     |
| C7     | Gudur > Switch11 > (Palantir, Edhil)            | 119       | /25     |
| C8     | Morgoth > Switch2 > (Erendis, Elrond)           | 61        | /26     |
| C9     | Valmar > Switch6 > (Imrahil, Utumno, Gwaith)    | 33        | /26     |
| C10    | Valmar > Switch5 > (Doriath, Arnor)             | 27        | /27     |
| C11    | Gudur > Switch10 > (IronCrown, Grond, Hobbiton) | 13        | /28     |
| C12    | Throne > Erebor                                 | 2         | /29     |
| B1     | (Fornost, Valinor, Valmar) > Switch3            | 3         | /29     |
| B2     | (Amroth, Morgoth, Throne) > Switch0             | 3         | /29     |
| A1     | Amonsul > Fornost                               | 2         | /30     |
| A2     | Amonsul > Eregion                               | 2         | /30     |
| A3     | Amonsul > Minastir                              | 2         | /30     |
| A4     | Eregion > Numenor                               | 2         | /30     |
| A5     | Numenor > Guldur                                | 2         | /30     |
| A6     | Numenor > Mordor                                | 2         | /30     |
| A7     | Mordor > Erain                                  | 2         | /30     |
| A8     | Minastir > Amroth                               | 2         | /30     |
| A9     | Minastir > Anor                                 | 2         | /30     |
| Total  |                                                 | 3207      | /20     |

## C. VLSM

### 1. VLSM Routes

| Subnet | Network ID                                      | Netmask         | Block Size | NID          | Broadcast    | Gateway/Start | End          |
| ------ | ----------------------------------------------- | --------------- | ---------- | ------------ | ------------ | ------------- | ------------ |
| C1     | Numenor > Switch7 > (Arthedain, Mirdain)        | 255.255.252.0   | 1024       | 10.87.0.0    | 10.87.3.255  | 10.87.0.1     | 10.87.3.254  |
| C2     | Anor > Switch1 > (Silmarils, Beacon)            | 255.255.252.0   | 1024       | 10.87.4.0    | 10.87.7.255  | 10.87.4.1     | 10.87.7.254  |
| C3     | Erain > Switch9 > (Melkor, Khazad)              | 255.255.254.0   | 512        | 10.87.8.0    | 10.87.9.255  | 10.87.8.1     | 10.87.9.254  |
| C4     | Erain > Switch8 > (Balrog, Gothmog, Thranduil)  | 255.255.254.0   | 512        | 10.87.10.0   | 10.87.11.255 | 10.87.10.1    | 10.87.11.254 |
| C5     | Valinor > Switch4 > (Shadow, Anarion, Lindon)   | 255.255.254.0   | 512        | 10.87.12.0   | 10.87.13.255 | 10.87.12.1    | 10.87.13.254 |
| C6     | Eregion > Switch12 > (Mirkwood, Morgul)         | 255.255.255.128 | 128        | 10.87.14.0   | 10.87.14.127 | 10.87.14.1    | 10.87.14.126 |
| C7     | Gudur > Switch11 > (Palantir, Edhil)            | 255.255.255.128 | 128        | 10.87.14.128 | 10.87.14.255 | 10.87.14.129  | 10.87.14.254 |
| C8     | Morgoth > Switch2 > (Erendis, Elrond)           | 255.255.255.192 | 64         | 10.87.15.0   | 10.87.15.63  | 10.87.15.1    | 10.87.15.62  |
| C9     | Valmar > Switch6 > (Imrahil, Utumno, Gwaith)    | 255.255.255.192 | 64         | 10.87.15.64  | 10.87.15.127 | 10.87.15.65   | 10.87.15.126 |
| C10    | Valmar > Switch5 > (Doriath, Arnor)             | 255.255.255.224 | 32         | 10.87.15.128 | 10.87.15.159 | 10.87.15.129  | 10.87.15.158 |
| C11    | Gudur > Switch10 > (IronCrown, Grond, Hobbiton) | 255.255.255.240 | 16         | 10.87.15.160 | 10.87.15.175 | 10.87.15.161  | 10.87.15.174 |
| C12    | Throne > Erebor                                 | 255.255.255.248 | 8          | 10.87.15.176 | 10.87.15.183 | 10.87.15.177  | 10.87.15.182 |
| B1     | (Fornost, Valinor, Valmar) > Switch3            | 255.255.255.248 | 8          | 10.87.15.184 | 10.87.15.191 | 10.87.15.185  | 10.87.15.190 |
| B2     | (Amroth, Morgoth, Throne) > Switch0             | 255.255.255.248 | 8          | 10.87.15.192 | 10.87.15.199 | 10.87.15.193  | 10.87.15.198 |
| A1     | Amonsul > Fornost                               | 255.255.255.252 | 4          | 10.87.15.200 | 10.87.15.203 | 10.87.15.201  | 10.87.15.202 |
| A2     | Amonsul > Eregion                               | 255.255.255.252 | 4          | 10.87.15.204 | 10.87.15.207 | 10.87.15.205  | 10.87.15.206 |
| A3     | Amonsul > Minastir                              | 255.255.255.252 | 4          | 10.87.15.208 | 10.87.15.211 | 10.87.15.209  | 10.87.15.210 |
| A4     | Eregion > Numenor                               | 255.255.255.252 | 4          | 10.87.15.212 | 10.87.15.215 | 10.87.15.213  | 10.87.15.214 |
| A5     | Numenor > Gudur                                 | 255.255.255.252 | 4          | 10.87.15.216 | 10.87.15.219 | 10.87.15.217  | 10.87.15.218 |
| A6     | Numenor > Mordor                                | 255.255.255.252 | 4          | 10.87.15.220 | 10.87.15.223 | 10.87.15.221  | 10.87.15.222 |
| A7     | Mordor > Erain                                  | 255.255.255.252 | 4          | 10.87.15.224 | 10.87.15.227 | 10.87.15.225  | 10.87.15.226 |
| A8     | Minastir > Amroth                               | 255.255.255.252 | 4          | 10.87.15.228 | 10.87.15.231 | 10.87.15.229  | 10.87.15.230 |
| A9     | Minastir > Anor                                 | 255.255.255.252 | 4          | 10.87.15.232 | 10.87.15.235 | 10.87.15.233  | 10.87.15.234 |

### 2. VLSM Topology

![topo-cpt-subnetted](images/topo-cpt-subnetted.png)

### 3. VLSM Configuration

**Amonsul Router Configuration**

```bash
enable
configure terminal
hostname Amonsul

interface FastEthernet0/0
 description CONNECTION_TO_INTERNET
 ip address dhcp
 ip nat outside
 no shutdown
 exit

interface FastEthernet0/1
 description LINK_TO_FORNOST
 ip address 10.87.15.201 255.255.255.252
 ip nat inside
 no shutdown
 exit

interface FastEthernet1/0
 description LINK_TO_EREGION
 ip address 10.87.15.205 255.255.255.252
 ip nat inside
 no shutdown
 exit

interface FastEthernet1/1
 description LINK_TO_MINASTIR
 ip address 10.87.15.209 255.255.255.252
 ip nat inside
 no shutdown
 exit

access-list 1 permit 10.87.0.0 0.0.255.255
ip nat inside source list 1 interface FastEthernet0/0 overload

ip route 10.87.12.0 255.255.254.0 10.87.15.202
ip route 10.87.15.64 255.255.255.192 10.87.15.202
ip route 10.87.15.128 255.255.255.224 10.87.15.202
! WANs (Inter-Router Links)
ip route 10.87.15.184 255.255.255.248 10.87.15.202

ip route 10.87.0.0 255.255.252.0 10.87.15.206
ip route 10.87.8.0 255.255.254.0 10.87.15.206
ip route 10.87.10.0 255.255.254.0 10.87.15.206
ip route 10.87.14.0 255.255.255.128 10.87.15.206
ip route 10.87.14.128 255.255.255.128 10.87.15.206
ip route 10.87.15.160 255.255.255.240 10.87.15.206

ip route 10.87.15.212 255.255.255.252 10.87.15.206
ip route 10.87.15.216 255.255.255.252 10.87.15.206
ip route 10.87.15.220 255.255.255.252 10.87.15.206
ip route 10.87.15.224 255.255.255.252 10.87.15.206

ip route 10.87.4.0 255.255.252.0 10.87.15.210
ip route 10.87.15.0 255.255.255.192 10.87.15.210
ip route 10.87.15.176 255.255.255.252 10.87.15.210

ip route 10.87.15.192 255.255.255.248 10.87.15.210
ip route 10.87.15.228 255.255.255.252 10.87.15.210
ip route 10.87.15.232 255.255.255.252 10.87.15.210

end
write memory
```

**Fornost Router Configuration**

```bash
enable
configure terminal
hostname Fornost

interface FastEthernet0/1
 description LINK_TO_AMONSUL
 ip address 10.87.15.202 255.255.255.252
 no shutdown
 exit

! Valinor=.185, Valmar=.186, Fornost=.188 (Your Choice)
interface FastEthernet0/0
 description LINK_TO_SWITCH3_WEST_DIST
 ip address 10.87.15.188 255.255.255.248
 no shutdown
 exit

ip route 0.0.0.0 0.0.0.0 10.87.15.201
ip route 10.87.12.0 255.255.254.0 10.87.15.185
ip route 10.87.15.64 255.255.255.192 10.87.15.186
ip route 10.87.15.128 255.255.255.224 10.87.15.186

end
write memory
```

**Valinor Router**

```bash
enable
configure terminal
hostname Valinor

interface FastEthernet0/0
 description LAN_VALINOR
 ip address 10.87.12.1 255.255.254.0
 no shutdown
 exit
 
interface FastEthernet0/1
 description LINK_TO_SWITCH3_WAN
 ip address 10.87.15.185 255.255.255.248
 no shutdown
 exit

ip route 0.0.0.0 0.0.0.0 10.87.15.188

end
write memory
```

**Valmar Router Configuration**

```bash
enable
configure terminal
hostname Valmar

interface FastEthernet0/0
 description LAN_VIA_SWITCH5
 ip address 10.87.15.129 255.255.255.224
 no shutdown
 exit

interface FastEthernet0/1
 description LAN_VIA_SWITCH6
 ip address 10.87.15.65 255.255.255.192
 no shutdown
 exit

interface FastEthernet1/0
 description LINK_TO_SWITCH3_WAN
 ip address 10.87.15.186 255.255.255.248
 no shutdown
 exit

ip route 0.0.0.0 0.0.0.0 10.87.15.188

end
write memory
```

**Eregion Router Configuration**

```bash
enable
configure terminal
hostname Eregion

interface FastEthernet0/0
 description LINK_TO_AMONSUL
 ip address 10.87.15.206 255.255.255.252
 no shutdown
 exit
 
interface FastEthernet0/1
 description LAN_EREGION
 ip address 10.87.14.1 255.255.255.128
 no shutdown
 exit

interface FastEthernet1/0
 description LINK_TO_NUMENOR
 ip address 10.87.15.213 255.255.255.252
 no shutdown
 exit

ip route 0.0.0.0 0.0.0.0 10.87.15.205
ip route 10.87.0.0 255.255.252.0 10.87.15.214
ip route 10.87.14.128 255.255.255.128 10.87.15.214
ip route 10.87.15.160 255.255.255.240 10.87.15.214
ip route 10.87.8.0 255.255.254.0 10.87.15.214
ip route 10.87.10.0 255.255.254.0 10.87.15.214
ip route 10.87.15.0 255.255.255.192 10.87.15.214
ip route 10.87.15.176 255.255.255.252 10.87.15.214

end
write memory
```

**Numenor Router Configuration**

```bash
enable
configure terminal
hostname Numenor

interface FastEthernet0/0
 description LAN_NUMENOR_HUGE
 ip address 10.87.0.1 255.255.252.0
 no shutdown
 exit
interface FastEthernet0/1
 description LINK_TO_EREGION
 ip address 10.87.15.214 255.255.255.252
 no shutdown
 exit

interface FastEthernet1/0
 description LINK_TO_GUDUR
 ip address 10.87.15.217 255.255.255.252
 no shutdown
 exit
 
interface FastEthernet1/1
 description LINK_TO_MORDOR
 ip address 10.87.15.221 255.255.255.252
 no shutdown
 exit


ip route 0.0.0.0 0.0.0.0 10.87.15.213
ip route 10.87.14.128 255.255.255.128 10.87.15.218
ip route 10.87.15.160 255.255.255.240 10.87.15.218
ip route 10.87.8.0 255.255.254.0 10.87.15.222
ip route 10.87.10.0 255.255.254.0 10.87.15.222
ip route 10.87.15.224 255.255.255.252 10.87.15.222

end
write memory
```

**Moldor Router Configuration**

```bash
enable
configure terminal
hostname Mordor

interface FastEthernet0/0
 description LINK_TO_NUMENOR
 ip address 10.87.15.222 255.255.255.252
 no shutdown
 exit

interface FastEthernet0/1
 description LINK_TO_ERAIN
 ip address 10.87.15.225 255.255.255.252
 no shutdown
 exit
 
ip route 0.0.0.0 0.0.0.0 10.87.15.221
ip route 10.87.8.0 255.255.254.0 10.87.15.226
ip route 10.87.10.0 255.255.254.0 10.87.15.226

end
write memory
```

**Erain Router Configuration**

```bash
enable
configure terminal
hostname Erain

interface FastEthernet0/0
 description LINK_TO_MORDOR
 ip address 10.87.15.226 255.255.255.252
 no shutdown
 exit

interface FastEthernet0/1
 description LAN_VIA_SWITCH9
 ip address 10.87.8.1 255.255.254.0
 no shutdown
 exit

! --- Interface to LAN 2 (Switch8) ---
! Subnet C4: 10.87.10.0/23
! Serves Balrog, Gothmog, Thranduil (469 hosts)
! Note: Using Module Port 1/0
interface FastEthernet1/0
 description LAN_VIA_SWITCH8
 ip address 10.87.10.1 255.255.254.0
 no shutdown
 exit

ip route 0.0.0.0 0.0.0.0 10.87.15.225

end
write memory
```

**Minastir Router Configuration**

```bash
enable
configure terminal
hostname Minastir

interface FastEthernet0/0
 description LINK_TO_AMONSUL
 ip address 10.87.15.210 255.255.255.252
 no shutdown
 exit

interface FastEthernet0/1
 description LINK_TO_AMROTH
 ip address 10.87.15.229 255.255.255.252
 no shutdown
 exit

interface FastEthernet1/0
 description LINK_TO_ANOR
 ip address 10.87.15.233 255.255.255.252
 no shutdown
 exit

ip route 0.0.0.0 0.0.0.0 10.87.15.209
ip route 10.87.4.0 255.255.252.0 10.87.15.234
ip route 10.87.15.192 255.255.255.248 10.87.15.230
ip route 10.87.15.0 255.255.255.192 10.87.15.230
ip route 10.87.15.176 255.255.255.252 10.87.15.230

end
write memory
```

**Amroth Router Configuration**

```bash
enable
configure terminal
hostname Amroth

interface FastEthernet0/1
 description LINK_TO_MINASTIR
 ip address 10.87.15.230 255.255.255.252
 no shutdown
 exit 

interface FastEthernet0/0
 description LINK_TO_SWITCH0_MULTI
 ip address 10.87.15.193 255.255.255.248
 no shutdown
 exit

ip route 0.0.0.0 0.0.0.0 10.87.15.229
ip route 10.87.15.0 255.255.255.192 10.87.15.194
ip route 10.87.15.176 255.255.255.252 10.87.15.195

end
write memory
```

**Anor Router Configuration**

```bash
enable
configure terminal
hostname Anor

interface FastEthernet0/0
 description LAN_ANOR_HUGE
 ip address 10.87.4.1 255.255.252.0
 no shutdown
 exit

interface FastEthernet0/1
 description LINK_TO_MINASTIR
 ip address 10.87.15.234 255.255.255.252
 no shutdown
 exit

ip route 0.0.0.0 0.0.0.0 10.87.15.233

end
write memory
```

#### 4. VLSM IP Address

| **Branch** | **Device Name**    | **Connected To**   | **IP Address** | **Subnet Mask**   | **Default Gateway** |
| ---------- | ------------------ | ------------------ | -------------- | ----------------- | ------------------- |
| **West**   | **PC Shadow**      | Switch4 (Valinor)  | `10.87.12.10`  | `255.255.254.0`   | `10.87.12.1`        |
| **West**   | **Laptop Lindon**  | Switch4 (Valinor)  | `10.87.12.11`  | `255.255.254.0`   | `10.87.12.1`        |
| **West**   | **Laptop Doriath** | Switch5 (Valmar)   | `10.87.15.130` | `255.255.255.224` | `10.87.15.129`      |
| **West**   | **PC Imrahil**     | Switch6 (Valmar)   | `10.87.15.66`  | `255.255.255.192` | `10.87.15.65`       |
| **South**  | **PC Mirkwood**    | Switch12 (Eregion) | `10.87.14.10`  | `255.255.255.128` | `10.87.14.1`        |
| **South**  | **Srv Arthedain**  | Switch7 (Numenor)  | `10.87.0.10`   | `255.255.252.0`   | `10.87.0.1`         |
| **South**  | **PC Palantir**    | Switch11 (Gudur)   | `10.87.14.130` | `255.255.255.128` | `10.87.14.129`      |
| **South**  | **PC IronCrown**   | Switch10 (Gudur)   | `10.87.15.162` | `255.255.255.240` | `10.87.15.161`      |
| **South**  | **PC Melkor**      | Switch9 (Erain)    | `10.87.8.10`   | `255.255.254.0`   | `10.87.8.1`         |
| **South**  | **Laptop Balrog**  | Switch8 (Erain)    | `10.87.10.10`  | `255.255.254.0`   | `10.87.10.1`        |
| **East**   | **PC Silmarils**   | Switch1 (Anor)     | `10.87.4.10`   | `255.255.252.0`   | `10.87.4.1`         |
| **East**   | **PC Erendis**     | Switch2 (Morgoth)  | `10.87.15.10`  | `255.255.255.192` | `10.87.15.1`        |
| **East**   | **Srv Erebor**     | Throne (Direct)    | `10.87.15.178` | `255.255.255.252` | `10.87.15.177`      |
