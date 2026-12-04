# AM0 Devs katkı ve yayın kuralları

## Uygulama yayınlarında politika onayı

Bir uygulamayı mağazada yayımlamadan, mevcut sürümünü güncellemeden veya kullanıcıya gösterilen politika belgesini değiştirmeden önce ilgili belgeleri [app-policies deposunda](https://github.com/AM0-Devs/app-policies) incelemeye açın.

- Uygulama kimliğiyle eşleşen belge bağlantılarını ve metinlerin gerçek sürüm ile mağaza beyanına uyduğunu kontrol edin.
- Belge paketinin onayını [politika onay sürecine](https://github.com/AM0-Devs/app-policies/blob/main/scripts/POLICY-APPROVAL.md) kaydedin. PR’ın son commit’i için yazardan bağımsız bir yetkili ekip üyesinin GitHub onayını alın.
- Üretim yayınından önce [merkezi GitHub Actions politika kontrolünün](https://github.com/AM0-Devs/app-policies/blob/main/.github/workflows/policy-release-gate.yml) başarılı sonucunu doğrulayın. Mağazaya elle yükleme yapıyorsanız ilgili başarılı kontrolü sürüm kaydına ekleyin.

Onay kaydı olmayan, taslak belgeye işaret eden veya onaydan sonra değişmiş politika paketini yeni üretim sürümünde kullanmayın.
