<p align="center"><img src="assets/banner.svg" width="100%" alt="Transformations and Rotations: Checking rotation matrices with NumPy"></p>

> *A learning project from 2019, kept for reference and no longer maintained. The work continues in [Whose left is it?, a library and a page about frames](https://github.com/sharathsrini/GPS_to_Local_Coordinates).*

Every robot keeps track of several frames: the world, the vehicle, each sensor. Moving a point between them means rotating and translating it. [`Quiz_2.ipynb`](Quiz_2.ipynb) works through the test every rotation matrix must pass.

A matrix $R$ is a valid rotation only if

$$\det(R) = 1 \quad\text{and}\quad R^{-1} = R^{T}$$

For each candidate matrix the notebook prints the determinant, the inverse and the transpose, so you can see at a glance which ones are real rotations and which ones also stretch or reflect space.

| Check | Rotation | Not a rotation |
|---|---|---|
| Determinant | exactly 1 | anything else (−1 means a reflection) |
| Inverse vs transpose | identical | different |
| Lengths and angles | preserved | changed |

### Run it

Open it in Colab with one click: [Quiz_2.ipynb on Colab](https://colab.research.google.com/github/sharathsrini/Transformation-and-Rotations/blob/master/Quiz_2.ipynb), or locally:

```bash
pip install numpy jupyter
jupyter notebook Quiz_2.ipynb
```

### Related

[GPS to Local Coordinates](https://github.com/sharathsrini/GPS_to_Local_Coordinates) uses a 2D rotation to put waypoints into the vehicle's frame.

### Credits

The matrices in the notebook come from a course quiz on rotations.

---

<sub>By <a href="https://github.com/sharathsrini">Sharath Srinivasan</a> · more work at <a href="https://sharathsrini.github.io">sharathsrini.github.io</a></sub>
