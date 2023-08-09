```mermaid
    flowchart TD
        DA{Fan}
        DA_A[fanCase_Height]
        DA_B[fanCase_Depth]
        DA_C[fanCase_Fillet]

        DA      --> DA_A
        DA      --> DA_B
        DA      --> DA_C

        A[fanEnclosure_HeightInterior]
        B[fanEnclosure_WallThickness]
        C[fanEnclosure_HeightExterior]
        D[fanEnclosure_Depth]
        F[cylinder_Protrusion]
        G[cylinder_RadiusOuter]
        H[cylinder_RadiusInner]
        I[gasket_Width]
        E[offset_Gasket_Neighbors]
        J[gasket_Fillet]


        RA1[ref_FDM_MinThickness]
        UA1[User Input]

        XA[x3dp_fanEnclosure]

        DA_A    --> A
        XA      --> A
        A       --> C

        UA1     --> B
        RA1     --> B
        B       --> C
        

        XA      --> D
        DA_B    --> D
        B       --> D

        E       --> J
        J       --> I
```