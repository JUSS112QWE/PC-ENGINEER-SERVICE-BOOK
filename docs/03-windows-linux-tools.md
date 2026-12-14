# Команды диагностики Windows и Linux

Команды ниже предназначены для сбора информации. Запускайте команды с повышенными правами только когда это действительно требуется. Перед ремонтом накопителя сохраните важные данные.

## Windows

### Сведения о системе и устройствах

```powershell
Get-ComputerInfo
msinfo32
Get-CimInstance Win32_Processor | Select-Object Name, NumberOfCores, NumberOfLogicalProcessors
Get-CimInstance Win32_PhysicalMemory | Select-Object Manufacturer, PartNumber, Capacity, Speed
Get-CimInstance Win32_DiskDrive | Select-Object Model, SerialNumber, Size, Status
```

### Диспетчер устройств и драйверы

```powershell
Get-PnpDevice -PresentOnly | Sort-Object Class, FriendlyName
driverquery /v
```

### События системы

```powershell
Get-WinEvent -LogName System -MaxEvents 100 |
  Select-Object TimeCreated, Id, LevelDisplayName, ProviderName, Message
```

### Состояние дисков

```powershell
Get-PhysicalDisk | Select-Object FriendlyName, MediaType, HealthStatus, OperationalStatus, Size
Get-Volume
```

SMART-атрибуты и расширенную диагностику лучше читать утилитой производителя накопителя или специализированным инструментом. Статус Windows не заменяет полный SMART-отчёт.

### Проверка системных файлов

```cmd
sfc /scannow
DISM /Online /Cleanup-Image /RestoreHealth
```

Не запускайте исправление файловой системы или восстановление ОС до оценки состояния диска и резервного копирования.

## Linux

### Аппаратная информация

```bash
sudo dmidecode -t system -t baseboard -t bios
lscpu
lsmem
lspci -nnk
lsusb
sudo lshw -short
```

### Накопители и разделы

```bash
lsblk -o NAME,MODEL,SERIAL,SIZE,TYPE,FSTYPE,MOUNTPOINTS
sudo fdisk -l
findmnt
```

### Журналы и загрузка

```bash
journalctl -b -p warning
journalctl -k -b
dmesg -T | tail -n 150
systemctl --failed
```

### Температуры и датчики

```bash
sensors
```

Если команда отсутствует, установите пакет из доверенного репозитория дистрибутива. Показания датчиков зависят от поддержки платы и драйверов.

## Принцип сбора отчёта

Сохраняйте вывод команд вместе с датой, моделью устройства и описанием симптома. Перед публикацией удаляйте серийные номера, имена пользователей, IP-адреса и другие персональные данные.
