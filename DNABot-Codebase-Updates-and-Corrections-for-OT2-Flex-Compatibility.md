This document serves as a guide for implementing Flex compatibility updates across the DNABot codebase.
---

# Labware Definitions for DNABot

## Issue
- Static labware IDs limit flexibility and adaptability for Flex hardware.

## Proposed Solution
1. Centralize labware definitions into a shared configuration file (e.g., `labware_config.json`):
   ```json
   {
       "clip_plate": "opentrons_flex_96_wellplate",
       "transfo_plate": "nest_96_wellplate_2ml_deep"
   }
  ```
2. Update references in scripts to use centralized definitions:
   ```python
   clip_plate = labware_config['clip_plate']
   ```

### **2. Error Handling**
# Error Handling Improvements for DNABot

## Issue
- Lack of validation for temperature inconsistencies during heat shock transformations.

## Proposed Solution
1. Add a runtime check for block temperature during transformations:
   ```python
   if tc_mod.block_temperature != 42:
       raise RuntimeError("Heat shock transformation temperature not set to 42°C.")
   ```

### **3. Pipetting Efficiencies**

# Pipetting Efficiencies in DNABot Workflows

## Issue
- Hardcoded pipetting speeds reduce adaptability for Flex hardware.

## Proposed Solution
1. Dynamically adjust pipetting speeds and flow rates for Flex compatibility:
   ```python
   pipette.flow_rate.aspirate = flex_config['aspirate_rate']
   pipette.flow_rate.dispense = flex_config['dispense_rate']
   pipette.mix(3, 20, well.bottom(1))
   ```

### **4. Clip Reaction Validation**

# Validation of Clip Reaction Parameters

## Issue
- Missing pre-checks for clip reaction parameters, leading to potential errors during execution.

## Proposed Solution
1. Add validation for clip reaction parameters:
   ```python
   if linker_volume < 5:
       raise ValueError("Linker volume must be greater than 5 µL.")
   ```

### **5. Simulation and Testing**

# Simulation and Testing Recommendations for DNABot

## Recommendation
- Use the Opentrons API simulator to test all updated workflows for Flex compatibility before deployment.

## Steps
1. Simulate clip reaction scripts.
2. Validate transformation workflows with 12-well plates.
3. Check purification logic with multi-channel pipettes.

---
# **Key Functions to Update**

### **1. `mix_prefixes_suffixes_function`**
- **File**: `/dnabot/template_ot2_scripts/MRes_clip_template_Thermocycler_Gen2_APIv2_19.py`
- **Purpose**: Handles pipetting and mixing for prefixes and suffixes.
- **Issues**:
  - Mixing parameters are static and not optimized for Flex.
- **Correction**:
  - Dynamically adjust mixing volumes and speeds:
    ```python
    pipette.mix(3, 15, well.bottom(1), rate=1.5)
    ```

---

### **2. `magbead` Function**
- **File**: `/dnabot/OLD_test_ot2_scripts/thermocycler_module.py`
- **Purpose**: Automates magnetic bead purification steps.
- **Issues**:
  - Fixed settling times may cause delays.
- **Correction**:
  - Allow parameterized settling times:
    ```python
    MAGDECK.engage(height=settling_time)
    ```

---

### **3. `heat_shock` Function**
- **File**: `/dnabot/template_ot2_scripts/transformation_template_2.8_Thermocycler_module_test.py`
- **Purpose**: Executes heat shock transformations.
- **Issues**:
  - Temperature settings are not dynamically validated.
- **Correction**:
  - Ensure temperature consistency:
    ```python
    if tc_mod.block_temperature != 42:
        raise RuntimeError("Block temperature not set correctly for heat shock.")
    ```

---

## **Additional Recommendations**
1. **Labware Definitions**:
   - Centralize labware definitions in a shared configuration file to improve maintainability.

2. **Testing and Validation**:
   - Run simulations using the Opentrons API simulator to validate changes before deployment.

3. **Documentation**:
   - Update docstrings in all scripts to reflect the changes made for Flex compatibility.

--- 
# **Key Files and Corrections**

### **1. `/dnabot/OLD_test_ot2_scripts/thermocycler_module.py`**
- **Purpose**: Handles Thermocycler operations.
- **Issues Identified**:
  - Outdated commands such as `set_block_temperature` and `open_lid` need updating for APIv2.19 and Flex compatibility.
  - Lid temperature handling is inconsistent across scripts.
  - Static handling of lid temperatures, causing inefficiencies in cooldowns.
  - Missing block temperature validation.
  - Hardcoded parameters for block max volume.
- **Corrections**:
  - Use Gen2-compatible commands:
    ```python
    tc_mod.set_lid_temperature(105)  # Flex-compatible lid temperature
    tc_mod.set_block_temperature(50, hold_time_minutes=45, block_max_volume=15)
    tc_mod.set_block_temperature(4, hold_time_minutes=2, block_max_volume=30)
    ```
   - Implement dynamic temperature control
   ```python
   # Dynamic temperature control
   tc_mod.set_block_temperature(50, hold_time_minutes=45, block_max_volume=15)
   if tc_mod.block_temperature != 4:
       raise RuntimeError("Thermocycler block not properly cooled.")
   tc_mod.deactivate_lid()  # Ensure lid is safely deactivated after run.

   ```
  - Update lid handling logic to support automated cooldowns and open/close states.

### **2. `/dnabot/dnabot_gui.py`**
- **Purpose**: User interface for parameter and script generation.
- **Issues Identified**:
  - Missing Flex-specific options for labware and modules.
  - Parameters for the purification and transformation steps need validation.
  - Missing validation for clip reaction parameters.
  - Inconsistent labware IDs.
  - Insufficient support for Flex hardware configurations.
- **Corrections**:
  - Add entries for Flex labware:
    ```python
    self.user_settings['labwares']['clip_plate']['id'] = "opentrons_flex_96_wellplate"
    ```
  - Validate user inputs for parameters like incubation times and bead ratios:
    ```python
    self.user_settings['parameters']['transfo_incubation_temp']['value'] = to_numeric_value(self.param_transfo_incubation_temp.get())
    self.user_settings['parameters']['purif_magdeck_height']['value'] = validate_height(self.param_purif_magdeck_height.get())
    ```

### **3. `/dnabot/template_ot2_scripts/MRes_clip_template_Thermocycler_Gen2_APIv2_19.py`**
- **Purpose**: Template for clip reaction scripts.
- **Issues Identified**:
  - Hardcoded labware definitions limit Flex adaptability:No validation for pipetting heights or flow rates.
  - Pipetting and mixing steps need optimization: Fixed volumes and hardcoded pipetting rates.
- **Corrections**:
  - Dynamically select labware:
    ```python
    destination_plate = tc_mod.load_labware('opentrons_flex_96_wellplate_200ul_pcr_full_skirt')
    ```
  - Implement improved mixing logic:
    ```python
    pipette.flow_rate.aspirate = 10
    pipette.flow_rate.dispense = 15
    pipette.mix(3, 20, destination_plate['A1'])
    ```

### **4. `/dnabot/template_ot2_scripts/transformation_template_2.8_Thermocycler_module_test.py`**
- **Purpose**: Template for transformation workflows.
- **Issues Identified**:
  - Volume handling for 12-well plates requires adjustment: Hardcoded volume limits for 12-well plates.
  - Thermocycler commands lack compatibility checks for Gen1 and Gen2: Missing validations for Gen1 and Gen2 Thermocycler compatibility.
- **Corrections**:
  - Add volume validation:
    ```python
    if sample_volume > 180:
        raise ValueError("Volume exceeds well capacity for 12-well plate.")
    ```
  - Update Thermocycler block settings:
    ```python
    tc_mod.set_block_temperature(42, hold_time_seconds=60)
    tc_mod.set_block_temperature(4, hold_time_seconds=120)
    ```

### **5. `/dnabot/template_ot2_scripts/clip_template_2.8_test.py`**
- **Purpose**: Legacy template for clip reactions.
- **Issues Identified**:
  - Deprecated API commands such as `load_labware` and `load_instrument`.
  - No error handling for incorrect labware or module loading
- **Corrections**:
  - Migrate to APIv2.19 standards:
    ```python
    pipette = protocol.load_instrument("p300_single_gen2", mount="left")
    ```
