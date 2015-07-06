CubicNoise generation is used to compute Perlin-Noise-like CubeMap, which is then injected into planet generation procedures.

Generating noise on 2D surface is easy, but make it wrappable as a Cubemap is trickier. Then, current solution uses a 3D noise -also easy, but at the cost of a lot of computation-, from which is then extracted a 2D "cubic shell" containing well wrapped noise.

This solution is so expansive it's what currently limit the maximal size of generated planets.

Here is presented a new solution to generated noisy cubemaps at a lower cost -ie, keep it 2D during the whole computation-.

    class CubicNoise {
        private int size;
        private float[6][size][size] squares;

        private Vector3[] XYZToFIJ (int x, int y, int z) {
            List<Vector3> r = new List<Vector3> ();
            if (x == 0) {
                r.Add (3, this.size - z, y);
            }
            if (x == this.size) {
                r.Add (1, z, y);
            }
            if (y == 0) {
                r.Add (5, x, z);
            }
            if (y == this.size) {
                r.Add (4, x, this.size - z);
            }
            if (z == 0) {
                r.Add (0, x, y);
            }
            if (z == this.size) {
                r.Add (2, this.size - x, y);
            }
            return r.ToArray();
        }
    }
