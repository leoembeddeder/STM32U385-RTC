# FlashEEPROM - Virtual EEPROM for STM32

## 📖 Description 
**FlashEEPROM** is a powerful library for emulating EEPROM memory based on the flash memory of the STM32 microcontroller. The library is built on HAL API functions and allows you to create multiple independent virtual EEPROM memory areas to conveniently minimize settings, telemetry, and other data in your program.

The library also implements mechanisms for saving flash memory resources and data protection.

## ✨ Features and Benefits

>### 🔋 **Saving Flash Memory**
>- **Cyclic Sector Usage** - does not erase flash memory until the entire sector is written. This significantly extends the lifespan of flash memory. >- **Smart Write** — **write_to_FlashEEPROM_if_new_data()** - an API function that saves data only when it changes, convenient for use in a program loop.

> ### 🛡️ **Data Integrity Monitoring and Protection**
>- **Optional CRC** — detects corruption during a power failure
>- **Auto Recovery** — loads the previous working version
>- **Read Status** — 0=OK, 1=recovered, 2=no data
>- **Safe-Overwrite Algorithm** — when using 2+ sectors, all data is saved to another sector before erasing the sector.

>### 🔌 **Wide STM32 Support**
The library supports STM32 F1, F4, and H7 series microcontrollers. To use microcontrollers of other series, add a description of the microcontroller's flash memory (similar to the existing ones) to the **FlashSectors.h** file.
>
>**Adding MCU support:**
>1. Add the **sector_info[]** array to **FlashSectors.h**
>2. Specify **{start, end, size_KB}** for each sector
>3. Check address continuity

## 🛠️ API Functions

| Function | Purpose | When to use |
|---------|------------|-------------------|
| **FlashEEPROM_init()** | EEPROM initialization | At program startup |
| **write_to_FlashEEPROM_if_new_data()** | Smart write | Saving settings, telemetry |
| **write_to_FlashEEPROM()** | Forced write | Emergency save, testing |
| **read_data_from_FlashEEPROM()** | Read with verification | Load configuration at startup |

## 📝 Quick Start
```c
// 1. Data structure definition
union
{
uint32_t data[3];
struct
{
uint16_t val_1;
uint16_t val_2;
uint32_t val_3;
float val_4;
};
}EEPROM;

// 2. Initialization
FLASH_EEPROM_h eeprom; // Defining the FLASH_EEPROM structure (There can be multiple structures, each for its own independent EEPROM)
FlashEEPROM_init(&eeprom, FLASH_SECTOR_3, 5, (uint32_t *)EEPROM.data, sizeof(EEPROM.data), CRC_CONTROL_ACTIVE);

// 3. Reading data from memory
uint32_t status = read_data_from_FlashEEPROM(&eeprom);

// 4. Calling in a loop
write_to_FlashEEPROM_if_new_data(&eeprom); // Data will only be written if any of the parameters (val_1, val_2, val_3, val_4) changes
```

## ⚡ Recommendations
- **Use 2+ sectors** to activate the safe page rewrite algorithm
- **Enable CRC** for critical data
- **Check read status** at system startup
- **Example of full code**: see **example_main.c**
