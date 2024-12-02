This document details the changes required to refactor the DNABot codebase using Object-Oriented Programming (OOP) principles. The changes ensure backward compatibility, expandability, and future integration of machine learning (ML) technologies.

---

## **Overview of Changes**

### **Files to Modify**
1. **`thermocycler_module.py`**:
   - Add a `Thermocycler` class for Gen1 and Gen2 compatibility.

2. **`dnabot_gui.py`**:
   - Centralize labware configurations.
   - Add support for dynamic liquid profiles.

3. **`MRes_clip_template_Thermocycler_Gen2_APIv2_19.py`**:
   - Integrate `Pipette` and `Thermocycler` classes.
   - Use functional programming for workflow tasks.

4. **`transformation_template_2.8_Thermocycler_module_test.py`**:
   - Add error handling for temperature mismatches and labware compatibility.

5. **`purification_template_2.8_test.py`**:
   - Introduce parameterized bead handling logic.

---

### **Files to Add**
1. **`instrument.py`**:
   - Define reusable instrument classes (`Pipette`, `Thermocycler`).

2. **`workflow.py`**:
   - Encapsulate experimental workflows into reusable methods.

3. **`liquid_profiles.py`**:
   - Manage dynamic liquid profiles for pipetting.

---

## **Code Changes**

### **1. Add Instrument Classes**

**File**: `instrument.py`

```python
class Instrument:
    def __init__(self, name, model):
        self.name = name
        self.model = model

class Pipette(Instrument):
    def __init__(self, name, model, mount):
        super().__init__(name, model)
        self.mount = mount
        self.liquid_profiles = {}

    def set_liquid_profile(self, name, aspirate_speed, dispense_speed):
        self.liquid_profiles[name] = {"aspirate": aspirate_speed, "dispense": dispense_speed}

    def aspirate(self, volume, location, profile=None):
        profile_data = self.liquid_profiles.get(profile, {})
        print(f"Aspirating {volume} µL at {location} with profile {profile_data}")

class Thermocycler(Instrument):
    def __init__(self, name, model, version):
        super().__init__(name, model)
        self.version = version

    def set_temperature(self, temp, hold_time=None):
        print(f"Setting Thermocycler to {temp}°C for {hold_time} seconds")
```


### **2. Workflow Encapsulation**

**File**: `workflow.py`
```python
class Workflow:
    def __init__(self, instruments):
        self.instruments = instruments

    def clip_reaction(self, clip_params):
        pipette = self.instruments["pipette"]
        thermocycler = self.instruments["thermocycler"]

        pipette.aspirate(clip_params["volume"], clip_params["source"])
        pipette.dispense(clip_params["volume"], clip_params["destination"])
        thermocycler.set_temperature(37, hold_time=300)

```
### **3. Centralized Labware Configuration**

**File**: `dnabot_gui.py`
```python
LABWARE_CONFIG = {
    "clip_plate": "opentrons_flex_96_wellplate",
    "transfo_plate": "nest_96_wellplate_2ml_deep",
    "mix_plate": "nest_96_wellplate_100ul_pcr_full_skirt"
}

def get_labware_config(name):
    return LABWARE_CONFIG.get(name, "Unknown labware")
```

### **4. Liquid Profiles**

**File**: `liquid_profiles.py`
```python
class LiquidProfile:
    def __init__(self, name, aspirate_speed, dispense_speed):
        self.name = name
        self.aspirate_speed = aspirate_speed
        self.dispense_speed = dispense_speed
```
### **5. Functional Programming Enhancements**

**File**: `MRes_clip_template_Thermocycler_Gen2_APIv2_19.py`
```python
def transfer_liquid(pipette, source, dest, volume, profile):
    pipette.aspirate(volume, source, profile)
    pipette.dispense(volume, dest, profile)
```
---
---

## **Ensuring Compatibility**

This section outlines the steps to maintain backward compatibility, enable expandability, and prepare the DNABot codebase for future ML integration.

---

### **Backward Compatibility**

1. **Support for Older API Versions**:
   - Identify deprecated API calls in scripts (e.g., `load_labware`, `load_instrument`).
   - Use conditional checks to ensure functionality across API versions:
     ```python
     if api_version >= 2.9:
         pipette = protocol.load_instrument("p300_single_gen2", mount="left")
     else:
         pipette = protocol.load_instrument("p300_single", mount="left")
     ```

   - Scripts using commands like `thermocycler.set_block_temperature` must adjust for Gen1 vs. Gen2:
     ```python
     if thermocycler.version == "gen1":
         thermocycler.set_block_temperature(temperature, hold_time_minutes=hold_time)
     else:
         thermocycler.set_block_temperature(temperature, block_max_volume=15)
     ```

   - Refer to the **commands** provided in `API-Version-2-Reference` for ensuring compatibility across versions.

2. **Default to Gen1 Thermocycler Commands**:
   - Use a fallback mechanism for Thermocycler operations if Gen2 is unavailable:
     ```python
     if "gen2" not in thermocycler.model.lower():
         print("Fallback to Gen1 Thermocycler commands.")
     ```

3. **Preserve Workflow Compatibility**:
   - Use factory patterns to initialize instruments dynamically based on configuration files:
     ```python
     class InstrumentFactory:
         @staticmethod
         def create_instrument(type, **kwargs):
             if type == "thermocycler":
                 return Thermocycler(**kwargs)
             elif type == "pipette":
                 return Pipette(**kwargs)
     ```

---

### **Expandability**

1. **Add New Labware Configurations**:
   - Centralize labware configurations in a shared JSON file (`labware_config.json`):
     ```json
     {
         "clip_plate": "opentrons_flex_96_wellplate",
         "transfo_plate": "nest_96_wellplate_2ml_deep",
         "purif_plate": "opentrons_96_deepwell_plate_200ul"
     }
     ```
   - Update the codebase to load configurations dynamically:
     ```python
     def get_labware(name):
         with open("labware_config.json", "r") as file:
             config = json.load(file)
         return config.get(name, "Unknown labware")
     ```

2. **Integrate New Workflows**:
   - Extend the `Workflow` class to encapsulate new workflows:
     ```python
     class AssemblyWorkflow(Workflow):
         def execute(self):
             print("Executing assembly workflow...")
     ```

   - Dynamically load new workflows via configuration:
     ```python
     workflow_mapping = {
         "clip_reaction": ClipReactionWorkflow,
         "assembly": AssemblyWorkflow
     }
     workflow = workflow_mapping.get("clip_reaction")()
     workflow.execute()
     ```

---

### **Future ML Integration**

1. **Use `LiquidProfile` for Training Data**:
   - Integrate `LiquidProfile` to log real-world pipetting parameters:
     ```python
     class LiquidProfile:
         def __init__(self, name, aspirate_speed, dispense_speed, viscosity=None):
             self.name = name
             self.aspirate_speed = aspirate_speed
             self.dispense_speed = dispense_speed
             self.viscosity = viscosity

         def log_data(self):
             data = {
                 "name": self.name,
                 "aspirate_speed": self.aspirate_speed,
                 "dispense_speed": self.dispense_speed,
                 "viscosity": self.viscosity
             }
             with open("liquid_profiles_log.json", "a") as log_file:
                 json.dump(data, log_file)
                 log_file.write("\n")
     ```

2. **Store Logs and Metadata**:
   - Implement structured logging for workflows to feed ML pipelines:
     ```python
     import json

     class WorkflowLogger:
         @staticmethod
         def log_event(event, metadata):
             with open("workflow_logs.json", "a") as log_file:
                 log_file.write(json.dumps({"event": event, "metadata": metadata}) + "\n")
     ```

   - Example usage:
     ```python
     WorkflowLogger.log_event("clip_reaction", {"volume": 20, "source": "A1", "destination": "B1"})
     ```

3. **Recommendation System**:
   - Use logs and liquid profiles to train a machine learning model for workflow optimization.
   - Example:
     - Recommend optimal pipetting speeds for high-viscosity liquids.
     - Suggest labware layouts for efficient workflows.

---

This approach ensures backward compatibility for legacy workflows, introduces expandability for new configurations and workflows, and prepares the system for ML-driven optimizations.

