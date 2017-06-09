### Tools
Basic:
* PerfView 
     * Intro: https://channel9.msdn.com/posts/Vance-Morrison-Performance-and-PerfView
     * (PerfView / VS Profiling / WPR-WPA relation is explained);
     * Tutorials: https://channel9.msdn.com/Series/PerfView-Tutorial
          * pdb loading;
     * Other videos (not wached):
          * https://channel9.msdn.com/Shows/Defrag-Tools/Defrag-Tools-113-PerfView-Part-1
          * https://channel9.msdn.com/Shows/Defrag-Tools/Defrag-Tools-114-PerfView-Part-2
          * https://channel9.msdn.com/Shows/Defrag-Tools/Defrag-Tools-115-PerfView-Part-3
          * https://channel9.msdn.com/Shows/Defrag-Tools/Defrag-Tools-117-PerfView-Part-5
* SOS.dll

Windows:
* WPR (recorder) / WPA (analyzer)
* PerfMon

Advanced:
* .NET Memory Profiler
     * Loop function call (put a breakpoint in the beginning of process);
     * Create two snapshots in the start break point (10-20 cycles between snapshots);
     * Apply filter to check leaks not in system dlls, but in the native application dlls;
* RedGate: ANTS Memory Profiler
* R#: DotMemory
* VS Professional: Profiling Tools;
    * Disadvantage: has no dynamic information when GC occurs and no memory consumption graphics;
* VS Ultimate: Profiling Tools;