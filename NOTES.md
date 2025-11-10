
---

## 📘 **notes.txt**

```text
Cisco Packet Tracer VLAN & SVIs switch virtual interfaces Lab

Σκοπός:
- Εξάσκηση στη δημιουργία VLANs και trunking
- Ρύθμιση inter-VLAN routing μέσω Switch layer 3

Σημεία προσοχής:
1. Όλες οι trunk ports να έχουν encapsulation dot1q.
2. Το default gateway κάθε VLAN να είναι η IP του virual interface σε κάθε subnet:
   - VLAN10 → 10.0.0.62
   - VLAN20 → 10.0.0.126
   - VLAN30 → 10.0.0.190
3. Έλεγχος με ping από κάθε PC προς:
   - PC του ίδιου VLAN
   - Gateway
   - PC άλλου VLAN

Εντολές ελέγχου:
- show vlan brief
- show interfaces trunk
- show ip interface brief
- ping <ip address>

Αν όλα λειτουργούν σωστά, το switch layer-3 θα δρομολογεί κανονικά μεταξύ VLANs.
