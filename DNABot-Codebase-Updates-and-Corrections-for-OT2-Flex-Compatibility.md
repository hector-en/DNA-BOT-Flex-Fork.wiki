# Solution for DNABot Script Issues

This document provides detailed solutions for each of the four DNABot scripts, including expanded code with clear comments to guide developers. The solutions address the issues focusing on compatibility, expandability, and maintainability.

# Summary of Problem Solutions for DNABot OT2 Flex Compatibility

---

## **Problem: Deck Slots and Well References**
### **Issue**:
- Hardcoded slot and well references (e.g., "A1", "B1") created rigidity in workflows.
- Limited adaptability to OT2 Flex deck configurations.

### **Solution**:
1. **Centralized Deck Configuration**:
   - Introduced a JSON file (`deck_config_experiment.json`) to define the mapping of slots to labware types.
     ```json
     {
         "slots": {
             "1": "nest_96_wellplate_100ul_pcr_full_skirt",
             "2": "nest_96_wellplate_100ul_pcr_full_skirt",
             "3": "opentrons_96_tiprack_300ul",
             "7": "Thermocycler"
         },
         "thermocycler_slots": [7]
     }
     ```
File: `deck_config_simulation.json`
   ```json
   {
       "slots": {
           "1": "opentrons_96_wellplate_200ul_flat",
           "2": "opentrons_96_tiprack_20ul",
           "3": "opentrons_96_tiprack_300ul"
       }
   }

   ```

2. **Dynamic Labware Loading**:
   - Created a function to dynamically load labware from the JSON file.
```python
import json

def load_deck(protocol, mode="experiment"):
    """
    Dynamically load labware based on the configuration.
    Parameters:
        mode (str): 'experiment' or 'simulation'.
    """
    config_file = (
        "dnabot/deck_config_experiment.json"
        if mode == "experiment"
        else "dnabot/deck_config_simulation.json"
    )
    
    with open(config_file, "r") as file:
        deck_config = json.load(file)

    return {
        slot: protocol.load_labware(labware_type, slot)
        for slot, labware_type in deck_config["slots"].items()
    }

```

3. **Dynamic Well Access**:
   - Updated scripts to access wells dynamically using the loaded deck configuration:
     ```python
     # For experiment
     deck = load_deck(protocol, mode="experiment")

     # For simulation
     deck = load_deck(protocol, mode="simulation")

     pipette.aspirate(30, deck["1"].wells_by_name()["A1"])
     pipette.dispense(30, deck["2"].wells_by_name()["B1"])
     ```

---

## **Problem: Thermocycler Compatibility**
### **Issue**:
- Gen1 and Gen2 Thermocyclers required different commands for lid and block temperature handling.

### **Solution**:
1. **Dynamic Thermocycler Handling**:
   - Introduced a function to detect the Thermocycler version and configure settings accordingly:
     ```python
     def handle_thermocycler(protocol, lid_temp, block_temp, hold_time):
         tc_mod = protocol.load_module("thermocycler")
         if "gen2" in tc_mod.model.lower():
             tc_mod.set_lid_temperature(lid_temp)
             tc_mod.set_block_temperature(block_temp, hold_time_minutes=hold_time)
         else:
             tc_mod.set_lid_temperature(lid_temp)
             tc_mod.set_block_temperature(block_temp, hold_time_minutes=hold_time, block_max_volume=15)
         return tc_mod
     ```

2. **Dynamic Slot Assignment**:
   - Thermocycler slots are dynamically assigned using the `thermocycler_slots` array in `deck_config.json`:
     ```python
     tc_mod = protocol.load_module("thermocycler", deck_config["thermocycler_slots"][0])
     ```

---

## **Problem: Workflow Execution**
### **Issue**:
- Inconsistent handling of pipetting parameters and Thermocycler tasks.

### **Solution**:
1. **Dynamic Pipetting Parameters**:
   - Adjusted well bottom clearance for OT2 Flex hardware:
     ```python
     pipette.well_bottom_clearance.aspirate = 1  # 1mm above bottom
     pipette.well_bottom_clearance.dispense = 2  # 2mm above bottom
     ```

2. **Flexible Workflow Definition**:
   - Updated workflows (e.g., Clip Reaction) to dynamically execute pipetting and Thermocycler tasks:
     ```python
     def clip_reaction(protocol, pipette, source, destination, tc_mod):
         pipette.aspirate(30, source)
         pipette.dispense(30, destination)
         tc_mod.close_lid()
         tc_mod.set_block_temperature(37, hold_time_minutes=30)
         tc_mod.open_lid()
     ```

---

## **Outcome**
- **Flexibility**: Deck slots and wells are dynamically configured via `deck_config.json`.
- **Compatibility**: Gen1 and Gen2 Thermocyclers are fully supported with runtime checks.
- **Scalability**: Workflows are modular and adapt seamlessly to OT2 Flex hardware setups.

Would you like more details or further breakdowns of any specific implementation? Let me know!

---

## **Script 1: Clip Reaction**

### **1. Deck Position Standardization**
**Centralized Deck Configuration**:
A JSON file (`deck_config.json`) to map slots to labware. This approach ensures consistency across workflows.

File: `dnabot/deck_config.json`

```json
{
    "slots": {
        "1": "nest_96_wellplate_100ul_pcr_full_skirt",
        "2": "nest_96_wellplate_100ul_pcr_full_skirt",
        "3": "opentrons_96_tiprack_300ul",
        "7": "Thermocycler"
    },
    "thermocycler_slots": [7]
}
```
**Code Integration**: This function loads labware dynamically based on the JSON file, reducing hardcoding.
File: `dnabot/template_ot2_scripts/MRes_clip_template_Thermocycler_Gen2_APIv2_19.py`
**Dynamic Thermocycler Handling**:
This ensures compatibility between Gen1 and Gen2 Thermocyclers. Runtime checks determine which commands to use.
```python
import json

# Load the deck configuration dynamically
def load_deck(protocol):
    """
    Load labware based on the configuration in 'deck_config.json'.
    """
    with open("dnabot/deck_config.json", "r") as config_file:
        deck_config = json.load(config_file)

    loaded_labware = {}
    for slot, labware_type in deck_config["slots"].items():
        loaded_labware[slot] = protocol.load_labware(labware_type, slot)
    
    return loaded_labware

# Handle Thermocycler compatibility
def handle_thermocycler(protocol, lid_temp, block_temp, hold_time):
    """
    Configure Thermocycler settings based on its version (Gen1 or Gen2).
    """
    tc_mod = protocol.load_module("thermocycler")
    
    if "gen2" in tc_mod.model.lower():
        print("Using Thermocycler Gen2")
        tc_mod.set_lid_temperature(lid_temp)
        tc_mod.set_block_temperature(block_temp, hold_time_minutes=hold_time)
    else:
        print("Using Thermocycler Gen1")
        tc_mod.set_lid_temperature(lid_temp)
        tc_mod.set_block_temperature(block_temp, hold_time_minutes=hold_time, block_max_volume=15)
    
    return tc_mod

# Define the Clip Reaction workflow
def clip_reaction(protocol, pipette, source, destination, tc_mod):
    """
    Execute a clip reaction workflow with pipette and Thermocycler.
    """
    pipette.well_bottom_clearance.aspirate = 1
    pipette.well_bottom_clearance.dispense = 2
    
    pipette.aspirate(30, source)
    pipette.dispense(30, destination)
    
    tc_mod.close_lid()
    tc_mod.set_block_temperature(37, hold_time_minutes=30)
    tc_mod.open_lid()
```
File: `dnabot/simulations/simulate_clip_reaction.py`
```python
import opentrons.simulate
from dnabot.template_ot2_scripts.MRes_clip_template_Thermocycler_Gen2_APIv2_19 import (
    load_deck,
    handle_thermocycler,
    clip_reaction
)

# Initialize the simulation protocol
protocol = opentrons.simulate.get_protocol_api("2.15")

# Load deck configuration
deck = load_deck(protocol)

# Load instruments and Thermocycler
pipette = protocol.load_instrument("p300_single_gen2", "left")
tc_mod = handle_thermocycler(protocol, lid_temp=105, block_temp=50, hold_time=45)

# Execute the clip reaction
clip_reaction(protocol, pipette, deck["1"].wells_by_name()["A1"], deck["2"].wells_by_name()["B1"], tc_mod)
```

### **4. Simulation and Testing**
Test the workflow using the Opentrons simulator.

```python
# Set pipetting clearance for Flex hardware
import opentrons.simulate

# Initialize the simulation protocol
protocol = opentrons.simulate.get_protocol_api("2.15")

# Load deck configuration
deck = load_deck(protocol)

# Load instruments and Thermocycler
pipette = protocol.load_instrument("p300_single_gen2", "left")
tc_mod = handle_thermocycler(protocol, lid_temp=105, block_temp=50, hold_time=45)

# Execute the clip reaction
clip_reaction(protocol, pipette, deck["1"].wells_by_name()["A1"], deck["2"].wells_by_name()["B1"], tc_mod)
```
---
## **Script 2: Purification**

### **1. Dynamic Bead Handling**
Use a parameterized function to adjust bead ratios based on sample volume.
File: `dnabot/template_ot2_scripts/purification_template_2.8_test.py`
```python
# Configure bead ratios dynamically
def configure_bead_ratios(sample_volume):
    """
    Adjust bead ratio based on the sample volume.
    """
    return 1.8 if sample_volume <= 100 else 2.0

# Engage Magnetic Module with compatibility for Gen1 and Gen2
def engage_magdeck(magdeck, settling_time):
    """
    Dynamically set the engagement height for Magnetic Module.
    """
    if "gen2" in magdeck.model.lower():
        magdeck.engage(height=settling_time * 1.5)
    else:
        magdeck.engage(height=settling_time)

# Define Purification Workflow
def purification_workflow(protocol, pipette, sample_volume, magdeck):
    """
    Perform a purification workflow with pipette and Magnetic Module.
    """
    bead_ratio = configure_bead_ratios(sample_volume)
    pipette.aspirate(bead_ratio * sample_volume, bead_container["A1"])
    pipette.dispense(bead_ratio * sample_volume, reaction_plate["B1"])
    engage_magdeck(magdeck, settling_time=3)
```

## **Script 3: Assembly**

### **1. Pipetting Logic**
Optimize pipetting flow rates for DNA assemblies.
File: `dnabot/template_ot2_scripts/MRes_assembly_template_Thermocycler_Gen2_APIv2_19.py`
```python
# Configure Thermocycler temperature profiles
def configure_thermocycler_temp(tc_mod, temperature_profile):
    """
    Apply a sequence of temperature profiles to the Thermocycler.
    """
    for step in temperature_profile:
        tc_mod.set_block_temperature(step["temperature"], hold_time_seconds=step["hold_time"])

# Example workflow
def assembly_workflow(protocol, pipette, assembly_plate, tc_mod):
    """
    Perform an assembly workflow using pipette and Thermocycler.
    """
    pipette.flow_rate.aspirate = 15
    pipette.flow_rate.dispense = 20
    pipette.mix(5, 50, assembly_plate["B1"])

    temperature_profile = [
        {"temperature": 37, "hold_time": 600},
        {"temperature": 16, "hold_time": 900}
    ]
    configure_thermocycler_temp(tc_mod, temperature_profile)

```
---
## **Script 4: Transformation**

### **1. Heat Shock Validation**
Ensure the Thermocycler reaches the correct temperature for heat shock.
File: ' dnabot/template_ot2_scripts/transformation_template_2.8_Thermocycler_module_test.py' 
```python
# Validate Thermocycler heat shock temperature
def validate_heat_shock_temp(tc_mod):
    """
    Ensure that the Thermocycler is at the correct temperature for heat shock.
    """
    if tc_mod.block_temperature != 42:
        raise RuntimeError("Heat shock temperature not set to 42°C.")

# Load labware for transformation
def load_transformation_labware(protocol):
    """
    Initialize transformation-specific labware.
    """
    labware_config = {
        "1": "nest_12_reservoir_15ml",
        "3": "opentrons_96_tiprack_300ul",
        "7": "Thermocycler"
    }
    return {slot: protocol.load_labware(labware, slot) for slot, labware in labware_config.items()}

# Validate well volume
def validate_well_volume(volume, max_capacity=200):
    """
    Ensure that the volume does not exceed well capacity.
    """
    if volume > max_capacity:
        raise ValueError("Volume exceeds well capacity.")

```