# OSPF Area Types Lab (GNS3)

Multi-area OSPF lab with a normal area, a stub area, a totally stubby area, and an NSSA, plus an EIGRP domain redistributed into OSPF. The task list comes from a course lab. I configured and verified every step myself and documented the results here.

![Topology](images/topology.png)

**Platform:** GNS3. Routers run IOS 12.4 (R2, R3, R4, R5, R7, R9, R11) and IOS 15.3 (R1, R8). [add the router models from `show version`]

## Design

| Area | Type | ABR | Internal router(s) |
|---|---|---|---|
| 0 | Backbone | R1 and the ABRs | |
| 1 | Normal | R2 | R6 |
| 2 | Stub | R3 | R7 |
| 3 | Totally stubby | R5 | R9 |
| 4 | NSSA | R4 | R8 (ASBR), R11 |

- **R10** runs EIGRP 100 with R8. R8 redistributes between EIGRP and OSPF, so 150.1.110.110 (R10's loopback) and 192.168.108.0/24 enter OSPF as external routes. The OSPF-into-EIGRP direction has no seed metric configured, so only EIGRP into OSPF is exercised in this lab.
- **R9** redistributes two connected networks, 100.1.90.0/24 (FastEthernet0/0) and 200.1.90.0/24 (FastEthernet0/1), using `redistribute connected subnets` with a route-map (`match interface`). These are the "external routes" used in the tasks.
- Loopbacks are 150.1.X.X, one per router, used as router IDs. Links are 192.168.X.0/24, where the third octet identifies the two routers.

## Tasks and results

### Task 1: Area 2 as a stub area
Block external routes from Area 2, and keep reachability to them.

```
! R3 (ABR) and R7
router ospf 1
 area 2 stub
```

| | R7 before | R7 after |
|---|---|---|
| External routes (`O E2`) | 4 (100.1.90.0, 200.1.90.0, 192.168.108.0, 150.1.110.110) | none |
| Default route | none | `O*IA 0.0.0.0/0 [110/11]` via R3 |
| `O` / `O IA` routes | present | still present |

![R7 before](images/area2-r7-before.png)
![R7 after](images/area2-r7-stub.png)

The stub flag is carried in the hello, so it has to be set on every router in the area. Removing it on only one router drops the adjacency.

### Task 2: Area 3 as a totally stubby area
Also block inter-area routes, and keep reachability.

```
! R5 (ABR) and R9
router ospf 1
 area 3 stub
! R5 only
 area 3 stub no-summary
```

- R9 has only its own routes and `O*IA 0.0.0.0/0 [110/2]` via R5.
- R9 is also an ASBR (it redistributes two connected networks). A stub area cannot contain an ASBR, because type 5 LSAs are not allowed in it. As a result, 100.1.90.0 and 200.1.90.0 disappear from R5, R4 and R1.

![R9 totally stubby](images/area3-r9-totally-stub.png)
![R4 without the routes](images/area3-r4-routes-gone.png)

**Note:** Area 3 was temporarily reverted to a normal area while testing Tasks 4 and 5 (see "Problems I hit"), and is totally stubby again in the final configs.

### Task 3: Area 4 as an NSSA
Block external routes from the backbone, but let the EIGRP routes in and out.

```
! R4 (ABR), R8, R11
router ospf 1
 area 4 nssa
```

- Inside Area 4, R11 shows 150.1.110.110 as `O N2 [110/20]`.
- On R1, the same route shows as `O E2 [110/20]`. R8 originates it as a type 7 LSA, and the ABR (R4) translates it to type 5.

![R11 N2](images/area4-r11-n2.png)
![R1 E2](images/area4-r1-e2.png)

### Task 4: NSSA with a default route
Give Area 4 reachability to the external routes from the backbone.

```
! R4 (ABR)
router ospf 1
 area 4 nssa default-information-originate
```

- R8 and R11 now show `O*N2 0.0.0.0/0 [110/1]`.
- R11 and R8 can ping 100.1.90.90 and 200.1.90.90.
- In R4's exported config this option no longer appears, because Task 5 replaced it (see below).

![Pings from R8 and R11](images/area4-pings.png)

### Task 5: Totally NSSA
Also block inter-area routes into Area 4.

```
! R4 (ABR) only
router ospf 1
 area 4 nssa no-summary
```

- R8 and R11 keep only their intra-area routes plus an `O*IA` default (`[110/2]` on R8, `[110/12]` on R11).
- R4's exported config shows only `area 4 nssa no-summary`. This is the final (totally NSSA) version, and entering the command again replaced the Task 4 option. With `no-summary`, the ABR originates the default route itself as an inter-area route.
- Pings and traceroutes to 100.1.90.90 and 200.1.90.90 still work (R11, R8, R4, R1, R5, R9).

![R8 totally NSSA](images/area4-r8-totally-nssa.png)
![R11 totally NSSA](images/area4-r11-totally-nssa.png)
![Pings](images/area4-totally-nssa-pings.png)

## Problems I hit

**Task 4 ping failed (`U` replies).** R11 had the `O*N2` default route, but pings to 100.1.90.90 failed:

```
R11(config)#do ping 100.1.90.90 source 150.1.11.11
Packet sent with a source address of 150.1.11.11
UUUUU
Success rate is 0 percent (0/5)
```

**Cause:** Area 3 was still totally stubby, and R9 (the ASBR for 100.1.90.0 and 200.1.90.0) sits inside it. A stub area blocks type 5 LSAs, so those routes never left Area 3. R4 had no route to forward the traffic to, and returned unreachable. The default route only tells Area 4 to send external traffic to the ABR, and does not tell the ABR how to reach it.

**Fix:** remove the stub commands on R5 and R9 so Area 3 is a normal area. R4 then learned both routes as `O E2`, and the pings succeeded. Area 3 was set back to totally stubby afterwards, so in the final configs the two networks are again reachable only from inside Area 3.

## Key points
- LSA types: 1 (every router), 2 (DR), 3 (ABR, inter-area routes), 4 (ABR, route to the ASBR), 5 (ASBR, external routes), 7 (ASBR inside an NSSA, translated to 5 by the ABR).
- Stub and totally stubby areas cannot contain an ASBR. An NSSA can.
- `no-summary` goes on the ABR only. `stub` and `nssa` must match on every router in the area.
- An NSSA gets no default route automatically. `default-information-originate`, or `no-summary`, adds one.

## Extras
[Add each section after you've run it, and delete any you don't.]
- **Manual summarization:** `area 1 range ...` on R2, with Area 0's table before and after.
- **MD5 authentication** in area 0, with the symptom of a mismatched key.
- **E1 against E2** for the EIGRP route, with the metrics at two routers.
- **Failure test:** remove `stub` on one router in Area 2, and the adjacency drop in `show ip ospf neighbor`.

## Files
- `configs/`: running configs for R1, R2, R3, R4, R5, R7, R8, R9 and R11 (R6 and R10 are not included). Final state: Area 2 stub, Area 3 totally stubby, Area 4 totally NSSA. The Task 4 and Task 5 pings were run while Area 3 was a normal area.
- `images/`: topology and verification screenshots.
