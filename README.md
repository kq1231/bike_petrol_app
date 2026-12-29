# Bike Petrol App

Know how much petrol is left in your motorbike before you set off.

Many motorbikes have no reliable fuel gauge. This app works it out instead: it adds up your refills, takes away what your journeys used, and shows what should be left.

- **Dashboard:** petrol left, total refills and total used.
- **Journeys:** log a ride, and the app works out the litres from the distance and your bike's mileage.
- **Routes:** save the trips you make often, and see which ones you have enough petrol for.
- **Warnings:** a banner tells you when the petrol left covers only your shortest routes, or none.

Everything stays on your phone, in an [ObjectBox](https://objectbox.io/) database.

## Run it

```bash
flutter pub get
flutter run
```

Add your bike and its mileage in km per litre first, because every estimate depends on it.

## How it's built

Flutter and Riverpod, with one folder per feature in `lib/features/`. The dashboard asks the database for the totals instead of loading every record, so it stays quick as the history grows. See `dashboard_repository.dart`.
