# Pugh Chart

| Design Objectives | Weights | Design 1 | Design 2 (Datum) | Design 3 | Design 4 |
|-------------------|---------|----------|------------------|----------|----------|
| Safety | 9 | ++ | Datum | ++ | + |
| Ease of Use | 7 | ++ | Datum | + | - |
| Portability | 5 | + | Datum | + | + |
| Use of Standard Components | 6 | ++ | Datum | + | + |
| Cost | 6 | - | Datum | - | 0 |
| **Score (+)** |  | **49** |  | **36** | **20** |
| **Score (-)** |  | **6** |  | **13** | **7** |
| **Total Score** |  | **43** | **0** | **23** | **13** |

## Justification

- Design 1 achieved the highest score (43) and is selected as the preferred concept.
- It performs better than the datum in terms of safety, ease of use, portability, and use of standard components.
- Although its cost is slightly higher, the advantages outweigh the disadvantage.
- Design 3 scored 23, showing moderate improvement over the datum.
- Design 4 scored 13, offering fewer advantages and lower overall performance.
- Therefore, Design 1 is chosen for further development and implementation.


#  Justifications for Score Given

| Design No. | Objective | Score Allocated | Justification for the Score |
|------------|-----------|----------------:|-----------------------------|
| 1 | Safety | 18 | Automated operation reduces direct human interaction with moving parts, improving overall safety. |
| 1 | Ease of Use | 14 | Single-button operation and automated sequence make the system easy to use. |
| 1 | Portability | 5 | Compact design allows easy transportation and installation. |
| 1 | Use of Standard Components | 12 | Utilizes readily available components such as motors, microcontrollers, sensors, and speakers. |
| 1 | Cost | -6 | Additional automation features increase the implementation cost. |
| 2 (Datum) | Safety | 0 | Used as the reference (datum) for comparison. |
| 2 (Datum) | Ease of Use | 0 | Used as the reference (datum) for comparison. |
| 2 (Datum) | Portability | 0 | Used as the reference (datum) for comparison. |
| 2 (Datum) | Use of Standard Components | 0 | Used as the reference (datum) for comparison. |
| 2 (Datum) | Cost | 0 | Used as the reference (datum) for comparison. |
| 3 | Safety | 18 | Provides good safety through automated mechanisms and controlled operation. |
| 3 | Ease of Use | 7 | Requires slightly more user interaction compared to Design 1. |
| 3 | Portability | 5 | Portable construction with manageable size and weight. |
| 3 | Use of Standard Components | 6 | Mostly uses standard components with a few specialized mechanisms. |
| 3 | Cost | -13 | Higher cost due to additional mechanisms and hardware. |
| 4 | Safety | 9 | Offers basic safety features but less automation than Design 1. |
| 4 | Ease of Use | -7 | Increased manual intervention reduces ease of use. |
| 4 | Portability | 5 | Portable and convenient to relocate. |
| 4 | Use of Standard Components | 6 | Employs commonly available components. |
| 4 | Cost | 0 | Cost is approximately equal to the datum design. |


# Selected Design

# Selected Design

![Selected Design]("
<img width="1600" height="1243" alt="WhatsApp Image 2026-06-12 at 10 23 42 PM" src="https://github.com/user-attachments/assets/40371141-a5fc-4590-bb1a-c2094afd7191" />
")

# PRODUCT ARCHITECTURE

#  FUNCTION CLUSTERING


![Selected Design]("
<img width="855" height="452" alt="Screenshot (101)" src="https://github.com/user-attachments/assets/a05a9e09-312a-49e7-b9d1-1e81592a34a5" />
")

# 5.5 Subsystem List

| SL. No. | Subsystem | Description |
|---------|-----------|-------------|
| 1 | Aarti Unit | Handles the aarti plate and provides clockwise circular motion at constant speed. |
| 2 | Bell Unit | Holds and rings the bell in synchronization with the aarti operation. |
| 3 | Flower Dispensing Unit | Stores flower petals and controls their release during the ritual. |
| 4 | Prasad Dispensing Unit | Stores prasad and dispenses it automatically when required. |

# 5.6 Interaction Between Subsystems

## 5.6.1 Aarti Unit Interaction

| Aarti Unit | Bell Unit | Flower Dispensing Unit | Prasad Dispensing Unit |
|-------------|:---------:|:----------------------:|:----------------------:|
| **Spatial** | ✅ | ✅ | ✅ |
| **Data** | ✅ | ✅ | ✅ |
| **Material** | ❌ | ❌ | ❌ |

## 5.6.2 Bell Unit Interaction

| Bell Unit | Aarti Unit | Flower Dispensing Unit | Prasad Dispensing Unit |
|------------|:----------:|:----------------------:|:----------------------:|
| **Spatial** | ✅ | ❌ | ❌ |
| **Data** | ✅ | ✅ | ✅ |
| **Material** | ❌ | ❌ | ❌ |

## 5.6.3 Flower Dispensing Unit Interaction

| Flower Dispensing Unit | Aarti Unit | Bell Unit | Prasad Dispensing Unit |
|------------------------|:----------:|:---------:|:----------------------:|
| **Spatial** | ✅ | ❌ | ❌ |
| **Data** | ✅ | ✅ | ✅ |
| **Material** | ✅ | ❌ | ❌ |

## 5.6.4 Prasad Dispensing Unit Interaction

| Prasad Dispensing Unit | Aarti Unit | Bell Unit | Flower Dispensing Unit |
|------------------------|:----------:|:---------:|:----------------------:|
| **Spatial** | ✅ | ❌ | ❌ |
| **Data** | ✅ | ✅ | ✅ |
| **Material** | ✅ | ❌ | ❌ |