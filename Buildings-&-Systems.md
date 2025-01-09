# Buildings & Systems

In **H3X**, buildings are the backbone of your factory. Each building has a unique role, from processing resources to storing them, they interact through a dynamic connection system. This page covers the core building types and systems that make up your factory.

---

## 🏗️ **Building Types**

### 1. **Resource Extractors**
- Extracts raw resources like stone or wood from tiles containing resources.

### 2. **Storage Buildings**
- Holds raw materials for buildings like the Sawmill or Furnace, also acts like a buffer.

### 3. **Utility Buildings**
- **Connectable Buildings**: Framework-based structures with multiple connection points for resource transfer.
  - Examples: Most connectable building types, Eg: Furnace, Sawmill, etc.

---

## 🔗 **Connection System**

Buildings in **H3X** interact through a flexible connection system. Connections are managed via a singular dynamic connection manager, which allows modular links between buildings. For more info, take a look at the [connections and logic page.](https://github.com/zakmasood/HexRedone/wiki/Connections)

---

## 🔄 **Resource Processing**

The resource processing system revolves around recipes. Buildings like the **sawmill** use recipes to transform input resources into output products.

### **Example Workflow**
1. **Input Storage** holds `Wood`.
2. **Sawmill** pulls `Wood` and processes it into `Planks`.
3. **Output Storage** stores the `Planks` for later use.

This system can be configured dynamically via .JSON files.


---

## 📐 **Placement & Optimization**

### **Hex Grid Layout**
- Buildings must be placed on hex tiles, ensuring alignment with the grid system.
- Optimize building placement to minimize connection lengths and resource transfer time!

### **Tips for Optimization**
- Place storages centrally to reduce transportation time.
- More tips soon!

---

## 🔧 **Planned Features**
- **Energy Systems**: Add power requirements and generation to buildings.
- **Advanced Automation**: Introduce smart buildings with SI-Assisted Logistics [1]
- **Multiplayer Support**: Allow players to build factories together.
- **Modding Support**: Allow users to create their own buildings and mechanics!

---

[1]: Silly Intelligence™