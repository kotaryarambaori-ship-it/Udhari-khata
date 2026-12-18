# उधार खाता (Offline)

यह एक मोबाइल-फ्रेंडली, हिंदी उधार-खाता PWA है।

## सुविधाएँ
- बिना इंटरनेट चलाने के लिए service worker cache
- मोबाइल के browser में install / Add to Home Screen
- हर व्यक्ति की रकम का अपने आप कुल और सभी का grand total
- नाम और तारीख जोड़ना, नाम/तारीख/रकम edit करना और entry delete करना
- डेटा इसी मोबाइल के browser storage में रहता है
- JSON Backup और Restore

## GitHub Pages पर चलाएँ
1. Repository Settings → Pages खोलें।
2. Build and deployment में Source को GitHub Actions चुनें।
3. main branch पर push के बाद Actions workflow साइट publish करेगा।
4. साइट URL: https://kotaryarambaori-ship-it.github.io/Udhari-khata/

## Android पर install
1. ऊपर दिया गया साइट URL Chrome में खोलें (पहली बार इंटरनेट चालू रखें)।
2. ⋮ मेन्यू → Install app या Add to Home screen चुनें।
3. ऐप एक बार खुल जाने और offline cache तैयार होने के बाद इंटरनेट बंद करके भी इस्तेमाल करें।

## जरूरी बात
- हिसाब उसी मोबाइल और उसी browser/app storage में सेव रहता है; अपने आप दूसरे मोबाइल पर sync नहीं होता।
- ऐप का data हटाने या browser storage clear करने से पहले Backup डाउनलोड करें।
- Backup फाइल सुरक्षित रखें।
