# Import 3D fonts into game 

## Convert 3D font file to .dae

- Use [StarCitizen-UnityTools](https://github.com/budukratok/StarCitizen-UnityTools)

## Import glyph from .dae into game 3D font files

- Download modding tools package and find importer tool `apps/cfg-converter-3d-font/cfg-converter.exe`
- Open directory with importer tool in command line
- Execute importer tool with parameters to extend original 3D game font:
> cfg-converter.exe \<input cga file path\> -outdir \<output dir path\> -extendfontfile \<input dae file path\>

Example usage:
> cfg-converter.exe "D:\InnerThought\Orbitron.cga" -outdir "D:\InnerThought\out" -extendfontfile "D:\InnerThought\Orbitron.dae"

where:
- `D:\InnerThought\Orbitron.cga` - path to original game Orbitron.cga, Orbitron.cgam files (both should be in the same directory)
- `D:\InnerThought\Orbitron.dae` - path to `.dae` file with new glyph
- `D:\InnerThought\out` - directory where put extended Orbitron.cga, Orbitron.cgam
