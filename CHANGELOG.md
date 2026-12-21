# 1.2.1

- Chg: upgrade dependencies to latest: `serde` 1.0.230, `tokio` 1.55.0 and `bluest` 0.7.0 (macOS), plus transitive dependencies.
- Chg: (macOS) adapt to `bluest` 0.7, where getting the default Bluetooth adapter now returns a `Result`; any failure is reported as `Error::BluetoothAdapterNotFound`.

# 1.2.0

- Chg: upgrade all dependencies to latest, including `aes` 0.9, `ctr` 0.10 and `strum` 0.28.
- Fix: return `Error::InvalidDeviceEncryptionKey` instead of panicking when the device encryption key has the wrong length.
- Chg: remove unused import from README example and redundant `readme` key from `Cargo.toml`.

# 1.1.0

- Fix: Publicly export the `AuxInput` enum.

# 1.0.0

- Fix: add proper handling for NA values. Many fields that were `f32` are now `Option<f32>` to reflect that fact that fields can be NA.

# 0.7.0

- Add: support for AC Charger device type
- Fix: panic if you call `parse_manufacturer_data` with more than 24 bytes of data

# 0.6.0

- Chg: change type of `VeBusState.error` to `ErrorState`.
- Fix: correctly handle N/A values for `ErrorState` and `Mode`.
- Chg: Remove redundant dependency `block-padding`.

# 0.5.1

- Chg: make `AcInState` and `AlarmNotification` public.

# 0.5.0

- Add: support for VE.Bus device type.
- Add: `AcInState` and `AlarmNotification` enums for VE.Bus specific states.

# 0.4.1

- Fix: `open_stream` hangs at 100% CPU if the bluetooth adapter is disconnected.

# 0.4.0

- Chg: crate is no_std when bluetooth feature is off.
- Chg: put all bluetooth functionality behind a new 'bluetooth' feature.
- Fix: make `TestRecordState` public.
- Fix: rename `DeviceState::InverterState` to `DeviceState::Inverter`

# 0.3.1

- Fix: make more model structs public.
- Fix: doc tests

# 0.3.0

- Fix: `open_stream` stream ends after one item.
- Add: support for Inverter device type.
- Add: support for Battery Monitor device type.
