# Smart Perception for Situation Awareness in Robotic Manipulation Tasks

This repository contains the knowledge files supporting the implementation and evaluation of the methods presented in the paper "Smart Perception for Situation Awareness in
Robotic Manipulation Tasks". 
![PERCEPTION_MODULE_SCHEMA](images/perception_module_schema.png)


The knowledge folder contains the knowledge base components for the perception module, including ontologies, SPARQL queries, SWRL rules, and non-perceptive knowledge for robotic manipulation tasks.

## Citation

```
@ARTICLE{10500406,
  author={Ruiz-Celada, Oriol and Dalmases, Albert and Zaplana, Isiah and Rosell, Jan},
  journal={IEEE Access}, 
  title={Smart Perception for Situation Awareness in Robotic Manipulation Tasks}, 
  year={2024},
  volume={12},
  number={},
  pages={53974-53985},
  keywords={Robots;Ontologies;Robot sensing systems;Pose estimation;Cognition;Object detection;Manipulators;Perception;situation awareness;robotic manipulation;reasoning;ontologies},
  doi={10.1109/ACCESS.2024.3389091}}

```

## Folder Structure

```
knowledge/
├── non_perceptive_knowledge/
│   └── symbolic_regions.yaml
├── ontologies/
│   ├── beaware_ontology.owl
│   ├── proof_of_concept.owl
│   └── smart_perception.owl
├── SPARQL_queries/
│   ├── get_camera_detections.txt
│   ├── get_objects_pose.txt
│   ├── get_objects_region.txt
│   ├── get_objects_relationships.txt
│   └── proof_of_concept.txt
└── SWRL_rules/
    ├── proof_of_concept.txt
    └── ACTIVE_RULES/
        ├── spatial_relationship_problem.txt
        └── symbolic_region_problem.txt
```

## Contents

### 1. Ontologies (`ontologies/`)

Contains OWL (Web Ontology Language) files that define the semantic knowledge structure:

- **`beaware_ontology.owl`**: BeAware ontology to tie to the BeAware framework. See [BeAware Ontology Overview](/knowledge/ontologies/BeAware%20Ontology%20Overview.md)
- **`proof_of_concept.owl`**: Proof of concept ontology implementation
- **`smart_perception.owl`**: Core perception ontology defining objects, spatial relationships, regions, and perception-related concepts

### 2. SPARQL Queries (`SPARQL_queries/`)

SPARQL queries for retrieving information from the ontology knowledge base:

- **`get_camera_detections.txt`**: Queries which objects are perceived by each camera
  - Returns: camera, property ("perceives"), object

- **`get_objects_pose.txt`**: Retrieves the 6D pose (position and orientation) of detected objects
  - Returns: object, positionX, positionY, positionZ, orientationX, orientationY, orientationZ, orientationW (quaternion)

- **`get_objects_region.txt`**: Queries the symbolic region where objects are located
  - Returns: object, property ("isAtSymbolicRegion"), regionName

- **`get_objects_relationships.txt`**: Retrieves spatial relationships between objects
  - Returns: object1, relationship, object2
  - Supported relationships: `isBehindOf`, `isBelowOf`, `isCloseTo`, `isFarFrom`, `isHigherThan`, `isInFrontOf`, `isLeftOf`, `isLowerThan`, `isNextTo`

- **`proof_of_concept.txt`**: Example queries for proof of concept testing

### 3. SWRL Rules (`SWRL_rules/`)

Semantic Web Rule Language (SWRL) rules for inferring new knowledge from existing facts:

#### `proof_of_concept.txt`
- Example rule: Objects that are red can be picked by a robot
  ```
  Object(?obj), Robot(?robot), hasColor(?obj, Red) -> isPickableBy(?obj, ?robot)
  ```

#### `ACTIVE_RULES/`
Contains the active rule sets currently in use:

- **`spatial_relationship_problem.txt`**: Rules for inferring spatial relationships between objects
  - `isHigherThan`: Inferred when object1's Z position > object2's Z position
  - `isLeftOf`: Inferred when object1's Y position > object2's Y position
  - `isInFrontOf`: Inferred when object1's X position < object2's X position
  - `isCloseTo`: Inferred when Euclidean distance < 0.010 meters
  - `isFarFrom`: Inferred when Euclidean distance > 2 meters
  - `isOnTopOf`: Inferred when object1 is higher than object2 and XY distance < 0.3 meters

- **`symbolic_region_problem.txt`**: Rules for determining object location relative to symbolic regions
  - `isAtSymbolicRegion`: Inferred when object's pose is within region's 3D bounding box
  - `isAboveSymbolicRegion`: Inferred when object's Z position > region's maximum Z
  - `isBelowSymbolicRegion`: Inferred when object's Z position < region's minimum Z

### 4. Non-Perceptive Knowledge (`non_perceptive_knowledge/`)

#### `symbolic_regions.yaml`
Defines 3D spatial regions for the environment with their bounding boxes:

- **`table1`**: Main table region (X: [1.52, 3.52], Y: [-2.73, -0.73], Z: [0.78, 1.53])
- **`table2`**: Secondary table region (X: [1.03, 3.03], Y: [-0.47, 1.53], Z: [0.765, 1.73])
- **`table1_R`**: Right side of table1 (X: [1.52, 3.52], Y: [-2.73, -1.73], Z: [0.78, 1.53])
- **`table1_L`**: Left side of table1 (X: [1.52, 3.52], Y: [-1.73, -0.73], Z: [0.78, 1.53])

All coordinates are specified in meters relative to the world frame.

## Usage

The knowledge base is used by the perception system to:

1. **Store** semantic information about perceived objects, cameras, and spatial relationships
2. **Query** specific information using SPARQL queries (e.g., object poses, camera detections)
3. **Infer** new knowledge automatically using SWRL rules (e.g., spatial relationships, region membership)
4. **Reason** about the environment using symbolic regions and object properties


## File Formats

- **OWL files** (`.owl`): Ontology definitions in OWL/XML or RDF/XML format
- **SPARQL queries** (`.txt`): SPARQL 1.1 query language syntax
- **SWRL rules** (`.txt`): SWRL rule syntax for semantic reasoning
- **Symbolic regions** (`.yaml`): YAML configuration for 3D bounding boxes
