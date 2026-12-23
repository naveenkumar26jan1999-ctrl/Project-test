# Customer and stock data structure
customers = [
    {
        "code": "MBR/01",
        "name": "SRI VENKATESWARA JEWELLERY PALACE",
        "bal": 0,
    }
    # Add other customers here
]

stock = [
    {
        "code": "1001",
        "desc": "FANCY CHAIN (VS)",
        "h": 8.25,
        "j": 0.9375,
        "aq": 10.0,
        "sq": 0,
    }
    # Add other stock items here
]


# Bill calculation routine
def calculate_bill(items, katchas, hm_charge, gold_rate):
    pure_gold = 0
    total_hm = 0
    total_pcs = 0

    # Calculate for each item
    for item in items:
        gems = item["gems"]
        touch = item["touch"]
        pcs = item["pcs"]

        pu = ( gems * touch) / 100
        pure_gold += pu
        total_hm += pcs * hm_charge
        total_pcs += pcs

    # Calculate katcha and pure returned
    kp_total = 0
    katcha_deductions = [0, 0.25, 0.25, 0]
    for i, (kg, kp) in enumerate(katchas):
        dd = katcha_deductions[i]
        if kg and kp:
            pu = kg * (kp - dd) / 100
            kp_total += pu

    # Convert making charges to gold
    hm_in_gold = total_hm / gold_rate if gold_rate else 0

    # Net gold
    net_gold = pure_gold + hm_in_gold - kp_total

    result = {
        "pure_gold": round(pure_gold, 3),
        "kp_total": round(kp_total, 3),
        "hm_in_gold": round(hm_in_gold, 3),
        "net_gold": round(net_gold, 3),
        "total_amount": round(net_gold * gold_rate) if net_gold else 0,
    }
    return result


# Example bill calculation
sample_items = [
    {"pcs": 1, "gems": 10.0, "touch": 90.0},
    {"pcs": 2, "gems": 15.0, "touch": 91.6},
]

# [ Katcha gold, Katcha gold, Katcha gold, PURE]
sample_katchas = [(5.0, 92.0), (3.0, 91.6), (0, 0), (0, 0)]

bill_output = calculate_bill(sample_items, sample_katchas, hm_charge=30, gold_rate=12960)
print("Bill calculation:", bill_output)
