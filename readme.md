import javax.swing.BorderFactory;
import javax.swing.DefaultListModel;
import javax.swing.JButton;
import javax.swing.JFrame;
import javax.swing.JLabel;
import javax.swing.JList;
import javax.swing.JMenuBar;
import javax.swing.JPanel;
import javax.swing.JScrollPane;
import javax.swing.JSplitPane;
import javax.swing.JTabbedPane;
import javax.swing.JTextArea;
import javax.swing.JToolBar;
import javax.swing.ListSelectionModel;
import javax.swing.SwingUtilities;
import javax.swing.Timer;
import javax.swing.UIManager;
import javax.swing.WindowConstants;
import javax.swing.border.TitledBorder;
import javax.swing.text.BadLocationException;
import javax.swing.text.DefaultHighlighter;
import javax.swing.text.Highlighter;
import java.awt.BorderLayout;
import java.awt.Color;
import java.awt.Dimension;
import java.awt.Font;
import java.awt.event.ActionEvent;
import java.nio.charset.Charset;
import java.nio.charset.StandardCharsets;
import java.time.LocalTime;
import java.time.format.DateTimeFormatter;
import java.util.ArrayList;
import java.util.Arrays;
import java.util.LinkedHashMap;
import java.util.LinkedHashSet;
import java.util.List;
import java.util.Map;
import java.util.Objects;
import java.util.Set;

public class CobolJavaConversionLab extends JFrame {
    private static final DateTimeFormatter TIME = DateTimeFormatter.ofPattern("HH:mm:ss");
    private static final Color EXECUTION_HIGHLIGHT = new Color(255, 242, 176);
    private static final Color INSPECTION_HIGHLIGHT = new Color(224, 239, 255);

    private final RuntimeModel runtime = new RuntimeModel();

    private final DefaultListModel<StackFrame> stackListModel = new DefaultListModel<>();
    private final JList<StackFrame> stackList = new JList<>(stackListModel);
    private final DefaultListModel<DataRecord> dataRecordListModel = new DefaultListModel<>();
    private final JList<DataRecord> dataRecordList = new JList<>(dataRecordListModel);

    private final JTextArea sourceArea = fixedArea();
    private final JTextArea outputArea = fixedArea();
    private final JTextArea eventArea = fixedArea();
    private final JTextArea runtimeStackArea = fixedArea();
    private final JTextArea recordDetailsArea = fixedArea();
    private final JTextArea hexDumpArea = fixedArea();
    private final JTextArea configArea = fixedArea();
    private final JTextArea conversionArea = fixedArea();
    private final JTextArea breakpointArea = fixedArea();
    private final JLabel statusLabel = new JLabel("Ready");

    private final JButton resetButton = new JButton("Compile/Reset");
    private final JButton runButton = new JButton("Run");
    private final JButton stepButton = new JButton("Step");
    private final JButton stepIntoButton = new JButton("Step Into");
    private final JButton stepOverButton = new JButton("Step Over Call");
    private final JButton stepOutButton = new JButton("Step Out");
    private final JButton stopButton = new JButton("Stop");
    private final JButton saveButton = new JButton("Save Notes");

    private Timer runTimer;
    private StackFrame inspectedFrame;
    private List<Integer> renderedLineOffsets = List.of();

    public static void main(String[] args) {
        if (args.length > 0 && "--smoke".equals(args[0])) {
            smokeTest();
            return;
        }
        SwingUtilities.invokeLater(() -> {
            setLookAndFeel();
            CobolJavaConversionLab app = new CobolJavaConversionLab();
            app.setVisible(true);
        });
    }

    public CobolJavaConversionLab() {
        super("COBOL to Java Runtime Lab");
        setDefaultCloseOperation(WindowConstants.EXIT_ON_CLOSE);
        setMinimumSize(new Dimension(1200, 760));
        setSize(1500, 900);
        setLocationRelativeTo(null);

        buildUi();
        wireActions();

        runtime.installHardcodedWorkspace();
        resetRuntime();
    }

    private static void setLookAndFeel() {
        try {
            UIManager.setLookAndFeel(UIManager.getSystemLookAndFeelClassName());
        } catch (Exception ignored) {
            // Keep default Swing look and feel if the platform one is unavailable.
        }
    }

    private static void smokeTest() {
        RuntimeModel model = new RuntimeModel();
        model.installHardcodedWorkspace();
        model.reset();

        model.stepInto();
        model.stepInto();
        model.stepInto();
        require(model.frames().size() == 2, "PAYROLL should call TAXCALC");
        require("TAXCALC".equals(model.currentFrame().program.name), "current frame should be TAXCALC");

        model.stepInto();
        model.stepOverCall();
        require(model.frames().size() == 2, "step over should return to TAXCALC");
        require("TAXCALC".equals(model.currentFrame().program.name), "step over should inspect TAXCALC again");

        model.stepInto();
        require("90.63".equals(model.currentFrame().record("TAX-RESULT").field("TAX-AMOUNT").value),
                "tax amount should be computed");

        model.stepOut();
        require("PAYROLL".equals(model.currentFrame().program.name), "step out should return to PAYROLL");

        while (model.isActive()) {
            model.stepInto();
        }
        require(model.frames().isEmpty(), "program should finish");
        System.out.println("Smoke test passed.");
    }

    private static void require(boolean condition, String message) {
        if (!condition) {
            throw new IllegalStateException(message);
        }
    }

    private static JTextArea fixedArea() {
        JTextArea area = new JTextArea();
        area.setEditable(false);
        area.setFont(new Font(Font.MONOSPACED, Font.PLAIN, 13));
        area.setLineWrap(false);
        return area;
    }

    private void buildUi() {
        setLayout(new BorderLayout());
        setJMenuBar(new JMenuBar());
        add(toolbar(), BorderLayout.NORTH);
        add(workspace(), BorderLayout.CENTER);
        add(statusBar(), BorderLayout.SOUTH);
    }

    private JToolBar toolbar() {
        JToolBar toolbar = new JToolBar();
        toolbar.setFloatable(false);
        toolbar.add(saveButton);
        toolbar.addSeparator();
        toolbar.add(resetButton);
        toolbar.add(runButton);
        toolbar.add(stepButton);
        toolbar.add(stepIntoButton);
        toolbar.add(stepOverButton);
        toolbar.add(stepOutButton);
        toolbar.add(stopButton);
        return toolbar;
    }

    private JPanel statusBar() {
        JPanel panel = new JPanel(new BorderLayout());
        panel.setBorder(BorderFactory.createEmptyBorder(4, 8, 4, 8));
        panel.add(statusLabel, BorderLayout.WEST);
        return panel;
    }

    private JSplitPane workspace() {
        JSplitPane main = new JSplitPane(JSplitPane.HORIZONTAL_SPLIT);
        main.setLeftComponent(leftNavigator());

        JSplitPane centerRight = new JSplitPane(JSplitPane.HORIZONTAL_SPLIT);
        centerRight.setLeftComponent(centerPanel());
        centerRight.setRightComponent(rightInspectors());
        centerRight.setResizeWeight(0.62);

        main.setRightComponent(centerRight);
        main.setResizeWeight(0.18);
        return main;
    }

    private JTabbedPane leftNavigator() {
        stackList.setSelectionMode(ListSelectionModel.SINGLE_SELECTION);
        stackList.setFont(new Font(Font.MONOSPACED, Font.PLAIN, 13));

        JPanel runtimePanel = new JPanel(new BorderLayout(4, 4));
        runtimePanel.setBorder(BorderFactory.createEmptyBorder(6, 6, 6, 6));
        runtimePanel.add(titled(new JScrollPane(stackList), "Program Call Stack"), BorderLayout.CENTER);

        JTabbedPane lower = new JTabbedPane();
        configArea.setText(RuntimeModel.CONFIG_TEXT);
        conversionArea.setText(RuntimeModel.CONVERSION_TEXT);
        breakpointArea.setText(runtime.breakpointText());
        lower.addTab("Config", new JScrollPane(configArea));
        lower.addTab("Functions", new JScrollPane(conversionArea));
        lower.addTab("Breakpoints", new JScrollPane(breakpointArea));
        lower.setPreferredSize(new Dimension(260, 260));
        runtimePanel.add(lower, BorderLayout.SOUTH);

        JTabbedPane tabs = new JTabbedPane();
        tabs.addTab("Runtime", runtimePanel);
        tabs.addTab("Project", projectPanel());
        return tabs;
    }

    private JPanel projectPanel() {
        JTextArea area = fixedArea();
        area.setText("""
                Source Set
                  PAYROLL.cbl
                  TAXCALC.cbl
                  RATELOOK.cbl

                Config Set
                  PAYROLL.runconfig

                Rewrite idea:
                  Keep this chooser useful before execution.
                  Replace it with the runtime navigator once a
                  program is running or stopped at a breakpoint.
                """);
        JPanel panel = new JPanel(new BorderLayout());
        panel.setBorder(BorderFactory.createEmptyBorder(6, 6, 6, 6));
        panel.add(new JScrollPane(area), BorderLayout.CENTER);
        return panel;
    }

    private JSplitPane centerPanel() {
        sourceArea.setEditable(true);
        sourceArea.setFont(new Font(Font.MONOSPACED, Font.PLAIN, 14));

        JSplitPane split = new JSplitPane(JSplitPane.VERTICAL_SPLIT);
        split.setTopComponent(titled(new JScrollPane(sourceArea), "Source Editor / Debug View"));
        split.setBottomComponent(titled(new JScrollPane(outputArea), "Output"));
        split.setResizeWeight(0.68);
        return split;
    }

    private JSplitPane rightInspectors() {
        dataRecordList.setSelectionMode(ListSelectionModel.SINGLE_SELECTION);
        dataRecordList.setFont(new Font(Font.MONOSPACED, Font.PLAIN, 13));

        JTabbedPane detailsTabs = new JTabbedPane();
        detailsTabs.addTab("Fields", new JScrollPane(recordDetailsArea));
        detailsTabs.addTab("Memory", new JScrollPane(hexDumpArea));

        JSplitPane dataSplit = new JSplitPane(JSplitPane.HORIZONTAL_SPLIT);
        dataSplit.setLeftComponent(titled(new JScrollPane(dataRecordList), "DataRecords"));
        dataSplit.setRightComponent(titled(detailsTabs, "Selected Record"));
        dataSplit.setResizeWeight(0.36);

        JSplitPane executionSplit = new JSplitPane(JSplitPane.HORIZONTAL_SPLIT);
        executionSplit.setLeftComponent(titled(new JScrollPane(eventArea), "Events"));
        executionSplit.setRightComponent(titled(new JScrollPane(runtimeStackArea), "Runtime Stack"));
        executionSplit.setResizeWeight(0.52);

        JSplitPane right = new JSplitPane(JSplitPane.VERTICAL_SPLIT);
        right.setTopComponent(dataSplit);
        right.setBottomComponent(executionSplit);
        right.setResizeWeight(0.56);
        return right;
    }

    private static JPanel titled(java.awt.Component child, String title) {
        JPanel panel = new JPanel(new BorderLayout());
        panel.setBorder(new TitledBorder(title));
        panel.add(child, BorderLayout.CENTER);
        return panel;
    }

    private void wireActions() {
        resetButton.addActionListener(e -> resetRuntime());
        runButton.addActionListener(e -> runToBreakpointOrEnd());
        stepButton.addActionListener(e -> {
            stopRunTimer();
            runtime.stepInto();
            refreshAll(true);
        });
        stepIntoButton.addActionListener(e -> {
            stopRunTimer();
            runtime.stepInto();
            refreshAll(true);
        });
        stepOverButton.addActionListener(e -> {
            stopRunTimer();
            runtime.stepOverCall();
            refreshAll(true);
        });
        stepOutButton.addActionListener(e -> {
            stopRunTimer();
            runtime.stepOut();
            refreshAll(true);
        });
        stopButton.addActionListener(e -> {
            stopRunTimer();
            runtime.stop();
            refreshAll(false);
        });
        saveButton.addActionListener(e -> {
            runtime.event("Saved editor notes in memory for this demo.");
            refreshAll(false);
        });

        stackList.addListSelectionListener(e -> {
            if (!e.getValueIsAdjusting()) {
                inspectedFrame = stackList.getSelectedValue();
                refreshSourceAndInspectors(false);
            }
        });

        dataRecordList.addListSelectionListener(e -> {
            if (!e.getValueIsAdjusting()) {
                refreshSelectedRecord();
            }
        });
    }

    private void resetRuntime() {
        stopRunTimer();
        runtime.reset();
        inspectedFrame = runtime.currentFrame();
        refreshAll(false);
    }

    private void runToBreakpointOrEnd() {
        stopRunTimer();
        runTimer = new Timer(220, (ActionEvent e) -> {
            RuntimeModel.RunResult result = runtime.continueOneInstruction();
            refreshAll(true);
            if (result != RuntimeModel.RunResult.RUNNING) {
                stopRunTimer();
            }
        });
        runTimer.start();
    }

    private void stopRunTimer() {
        if (runTimer != null) {
            runTimer.stop();
            runTimer = null;
        }
    }

    private void refreshAll(boolean preferCurrentFrame) {
        refreshStack(preferCurrentFrame);
        refreshSourceAndInspectors(preferCurrentFrame);
        outputArea.setText(runtime.outputText());
        eventArea.setText(runtime.eventText());
        runtimeStackArea.setText(runtime.stackText());
        breakpointArea.setText(runtime.breakpointText());
        statusLabel.setText(runtime.statusText(inspectedFrame));
        updateButtonState();
    }

    private void refreshStack(boolean preferCurrentFrame) {
        StackFrame desired = preferCurrentFrame ? runtime.currentFrame() : inspectedFrame;
        stackListModel.clear();
        for (StackFrame frame : runtime.frames()) {
            stackListModel.addElement(frame);
        }
        if (desired == null) {
            desired = runtime.currentFrame();
        }
        inspectedFrame = desired;
        if (desired != null) {
            stackList.setSelectedValue(desired, true);
        }
    }

    private void refreshSourceAndInspectors(boolean preferCurrentFrame) {
        if (preferCurrentFrame || inspectedFrame == null || !runtime.frames().contains(inspectedFrame)) {
            inspectedFrame = runtime.currentFrame();
        }
        if (inspectedFrame == null) {
            sourceArea.setText("");
            dataRecordListModel.clear();
            recordDetailsArea.setText("");
            hexDumpArea.setText("");
            return;
        }

        renderSource(inspectedFrame);
        dataRecordListModel.clear();
        for (DataRecord record : inspectedFrame.records) {
            dataRecordListModel.addElement(record);
        }
        if (!inspectedFrame.records.isEmpty()) {
            DataRecord previous = dataRecordList.getSelectedValue();
            DataRecord selected = inspectedFrame.records.contains(previous) ? previous : inspectedFrame.records.get(0);
            dataRecordList.setSelectedValue(selected, true);
        }
        refreshSelectedRecord();
    }

    private void renderSource(StackFrame frame) {
        ProgramModel program = frame.program;
        StringBuilder text = new StringBuilder();
        List<Integer> offsets = new ArrayList<>();
        for (int i = 0; i < program.sourceLines.size(); i++) {
            offsets.add(text.length());
            text.append(String.format("%03d  %s%n", i + 1, program.sourceLines.get(i)));
        }
        sourceArea.setText(text.toString());
        renderedLineOffsets = offsets;

        sourceArea.getHighlighter().removeAllHighlights();
        highlightLine(frame.currentLineIndex(), frame == runtime.currentFrame() ? EXECUTION_HIGHLIGHT : INSPECTION_HIGHLIGHT);
        sourceArea.setCaretPosition(lineOffset(frame.currentLineIndex()));
    }

    private void highlightLine(int lineIndex, Color color) {
        if (lineIndex < 0 || lineIndex >= renderedLineOffsets.size()) {
            return;
        }
        int start = lineOffset(lineIndex);
        int end = lineIndex + 1 < renderedLineOffsets.size()
                ? renderedLineOffsets.get(lineIndex + 1)
                : sourceArea.getText().length();
        Highlighter highlighter = sourceArea.getHighlighter();
        try {
            highlighter.addHighlight(start, end, new DefaultHighlighter.DefaultHighlightPainter(color));
        } catch (BadLocationException ignored) {
            // Highlighting is only visual; the runtime state is still valid.
        }
    }

    private int lineOffset(int lineIndex) {
        if (lineIndex < 0 || lineIndex >= renderedLineOffsets.size()) {
            return 0;
        }
        return renderedLineOffsets.get(lineIndex);
    }

    private void refreshSelectedRecord() {
        DataRecord record = dataRecordList.getSelectedValue();
        if (record == null) {
            recordDetailsArea.setText("");
            hexDumpArea.setText("");
            return;
        }
        recordDetailsArea.setText(record.detailsText());
        hexDumpArea.setText(record.hexDumpText());
    }

    private void updateButtonState() {
        boolean active = runtime.isActive();
        runButton.setEnabled(active);
        stepButton.setEnabled(active);
        stepIntoButton.setEnabled(active);
        stepOverButton.setEnabled(active);
        stepOutButton.setEnabled(active && runtime.frames().size() > 1);
        stopButton.setEnabled(active);
    }

    private static final class RuntimeModel {
        static final String CONFIG_TEXT = """
                PAYROLL.runconfig
                -----------------
                ENTRY=PAYROLL
                REGION=4M
                CHARSET=EBCDIC-CP1047
                TRACE=CALLS,DATA,FILES
                SYSIN=MEMORY
                DD PAYMAST=MEMORY:PAYROLL-MASTER
                DD TAXTAB=MEMORY:TAX-RATES
                """;

        static final String CONVERSION_TEXT = """
                Business Functions
                ------------------
                PAYROLL
                  Orchestrates one employee pay calculation.

                TAXCALC
                  Candidate extraction unit for Java service.

                RATELOOK
                  Small lookup function; good first conversion.

                Rewrite target:
                  Compare COBOL frame state with Java function state
                  at matching breakpoints.
                """;

        private final Map<String, ProgramModel> programs = new LinkedHashMap<>();
        private final List<StackFrame> frames = new ArrayList<>();
        private final Set<String> compiledPrograms = new LinkedHashSet<>();
        private final Set<Breakpoint> breakpoints = new LinkedHashSet<>();
        private final List<String> output = new ArrayList<>();
        private final List<String> events = new ArrayList<>();
        private boolean stopped;

        void installHardcodedWorkspace() {
            programs.clear();
            programs.put("PAYROLL", ProgramModel.payroll());
            programs.put("TAXCALC", ProgramModel.taxcalc());
            programs.put("RATELOOK", ProgramModel.ratelook());

            breakpoints.clear();
            breakpoints.add(new Breakpoint("TAXCALC", 13));
            breakpoints.add(new Breakpoint("RATELOOK", 12));
        }

        void reset() {
            frames.clear();
            compiledPrograms.clear();
            output.clear();
            events.clear();
            stopped = false;

            compileIfNeeded("PAYROLL");
            StackFrame root = new StackFrame(1, programs.get("PAYROLL"), rootRecords());
            frames.add(root);
            event("Loaded config PAYROLL.runconfig");
            event("Created initial frame for PAYROLL");
            output.add("READY: PAYROLL compiled in memory. Press Step or Run.");
        }

        boolean isActive() {
            return !stopped && !frames.isEmpty();
        }

        List<StackFrame> frames() {
            return List.copyOf(frames);
        }

        StackFrame currentFrame() {
            if (frames.isEmpty()) {
                return null;
            }
            return frames.get(frames.size() - 1);
        }

        void stop() {
            stopped = true;
            event("Execution stopped by user.");
        }

        void stepInto() {
            if (!isActive()) {
                return;
            }
            executeOne(true);
        }

        void stepOverCall() {
            if (!isActive()) {
                return;
            }
            StackFrame frame = currentFrame();
            StepInstruction instruction = frame.currentInstruction();
            if (instruction != null && instruction.type == StepType.CALL) {
                int startingDepth = frames.size();
                executeOne(true);
                while (isActive() && frames.size() >= startingDepth + 1) {
                    executeOne(true);
                }
                event("Step-over stopped back in " + currentProgramName() + ".");
            } else {
                executeOne(true);
            }
        }

        void stepOut() {
            if (!isActive() || frames.size() <= 1) {
                return;
            }
            String startingProgram = currentProgramName();
            int targetDepth = frames.size() - 1;
            while (isActive() && frames.size() > targetDepth) {
                executeOne(true);
            }
            event("Step-out completed from " + startingProgram + " to " + currentProgramName() + ".");
        }

        RunResult continueOneInstruction() {
            if (!isActive()) {
                return RunResult.COMPLETE;
            }
            executeOne(true);
            if (!isActive()) {
                return RunResult.COMPLETE;
            }
            StackFrame frame = currentFrame();
            Breakpoint breakpoint = Breakpoint.fromFrame(frame);
            if (breakpoints.contains(breakpoint)) {
                event("Breakpoint hit at " + breakpoint + ".");
                return RunResult.BREAKPOINT;
            }
            return RunResult.RUNNING;
        }

        private void executeOne(boolean enterCalls) {
            StackFrame frame = currentFrame();
            if (frame == null) {
                return;
            }
            StepInstruction instruction = frame.currentInstruction();
            if (instruction == null) {
                returnFromCurrentFrame();
                return;
            }

            event("Executing " + frame.program.name + ":" + instruction.displayLineNumber());
            switch (instruction.type) {
                case DISPLAY -> {
                    output.add(frame.program.name + " DISPLAY: " + instruction.message);
                    frame.pc++;
                }
                case MOVE -> {
                    instruction.mutator.apply(frame);
                    frame.pc++;
                }
                case COMPUTE -> {
                    instruction.mutator.apply(frame);
                    frame.pc++;
                }
                case CALL -> {
                    if (enterCalls) {
                        callProgram(frame, instruction.callTarget);
                    } else {
                        frame.pc++;
                    }
                }
                case RETURN -> returnFromCurrentFrame();
            }
        }

        private void callProgram(StackFrame caller, String targetName) {
            compileIfNeeded(targetName);
            ProgramModel target = programs.get(targetName);
            if (target == null) {
                output.add("ABEND: missing program " + targetName);
                event("Call failed; program source not found: " + targetName);
                stopped = true;
                return;
            }
            List<DataRecord> records = switch (targetName) {
                case "TAXCALC" -> List.of(caller.record("PAYROLL-RECORD"), caller.record("TAX-RESULT"), DataRecord.calcWork());
                case "RATELOOK" -> List.of(caller.record("TAX-RESULT"), DataRecord.lookupWork());
                default -> List.of();
            };
            StackFrame callee = new StackFrame(frames.size() + 1, target, records);
            frames.add(callee);
            event("CALL " + targetName + " pushed frame depth " + callee.depth + ".");
        }

        private void returnFromCurrentFrame() {
            StackFrame finished = currentFrame();
            if (finished == null) {
                return;
            }
            frames.remove(frames.size() - 1);
            event("GOBACK from " + finished.program.name + ".");
            if (frames.isEmpty()) {
                output.add("COMPLETE: root program returned.");
                stopped = true;
                return;
            }
            StackFrame caller = currentFrame();
            caller.pc++;
            event("Resumed " + caller.program.name + " after call.");
        }

        private void compileIfNeeded(String programName) {
            if (compiledPrograms.add(programName)) {
                event("Compiled " + programName + " source in memory.");
                output.add("COMPILE: " + programName + " -> in-memory runnable form");
            } else {
                event("Reused compiled " + programName + " from memory cache.");
            }
        }

        private String currentProgramName() {
            StackFrame frame = currentFrame();
            return frame == null ? "<none>" : frame.program.name;
        }

        private static List<DataRecord> rootRecords() {
            return List.of(DataRecord.payrollRecord(), DataRecord.taxResult());
        }

        String outputText() {
            return String.join(System.lineSeparator(), output);
        }

        String eventText() {
            return String.join(System.lineSeparator(), events);
        }

        String stackText() {
            if (frames.isEmpty()) {
                return "Execution complete.";
            }
            StringBuilder text = new StringBuilder();
            for (int i = frames.size() - 1; i >= 0; i--) {
                StackFrame frame = frames.get(i);
                text.append(String.format("depth=%d  %-8s  line=%03d  pc=%d%n",
                        frame.depth,
                        frame.program.name,
                        frame.currentDisplayLine(),
                        frame.pc));
            }
            return text.toString();
        }

        String breakpointText() {
            StringBuilder text = new StringBuilder();
            for (Breakpoint breakpoint : breakpoints) {
                text.append(breakpoint).append(System.lineSeparator());
            }
            return text.toString();
        }

        String statusText(StackFrame inspected) {
            StackFrame current = currentFrame();
            if (current == null) {
                return "Execution complete.";
            }
            String marker = inspected == current ? "executing" : "inspecting";
            StackFrame frame = inspected == null ? current : inspected;
            return "%s %s line %03d | stack depth %d | compiled cache %s".formatted(
                    marker,
                    frame.program.name,
                    frame.currentDisplayLine(),
                    frames.size(),
                    compiledPrograms);
        }

        void event(String message) {
            events.add(TIME.format(LocalTime.now()) + "  " + message);
        }

        enum RunResult {
            RUNNING,
            BREAKPOINT,
            COMPLETE
        }
    }

    private enum StepType {
        DISPLAY,
        MOVE,
        COMPUTE,
        CALL,
        RETURN
    }

    private interface FrameMutator {
        void apply(StackFrame frame);
    }

    private static final class ProgramModel {
        final String name;
        final String businessFunction;
        final List<String> sourceLines;
        final List<StepInstruction> instructions;

        ProgramModel(String name, String businessFunction, List<String> sourceLines, List<StepInstruction> instructions) {
            this.name = name;
            this.businessFunction = businessFunction;
            this.sourceLines = sourceLines;
            this.instructions = instructions;
        }

        static ProgramModel payroll() {
            List<String> lines = Arrays.asList(
                    "IDENTIFICATION DIVISION.",
                    "PROGRAM-ID. PAYROLL.",
                    "DATA DIVISION.",
                    "WORKING-STORAGE SECTION.",
                    "01 PAYROLL-RECORD.",
                    "   05 EMPLOYEE-ID      PIC 9(6).",
                    "   05 GROSS-PAY        PIC 9(5)V99.",
                    "   05 STATE-CODE       PIC X(2).",
                    "01 TAX-RESULT.",
                    "   05 TAX-RATE         PIC 9V9999.",
                    "   05 TAX-AMOUNT       PIC 9(5)V99.",
                    "   05 TOTAL-TAX        PIC 9(5)V99.",
                    "PROCEDURE DIVISION.",
                    "MAIN-LOGIC.",
                    "    DISPLAY 'START PAYROLL'.",
                    "    MOVE 000125 TO EMPLOYEE-ID.",
                    "    CALL 'TAXCALC' USING PAYROLL-RECORD TAX-RESULT.",
                    "    ADD TAX-AMOUNT TO TOTAL-TAX.",
                    "    DISPLAY 'NET PAY COMPLETE'.",
                    "    GOBACK.");
            return new ProgramModel("PAYROLL", "Payroll orchestration", lines, List.of(
                    StepInstruction.display(14, "START PAYROLL"),
                    StepInstruction.move(15, frame -> frame.record("PAYROLL-RECORD").field("EMPLOYEE-ID").setValue("000125")),
                    StepInstruction.call(16, "TAXCALC"),
                    StepInstruction.compute(17, frame -> {
                        DataRecord tax = frame.record("TAX-RESULT");
                        tax.field("TOTAL-TAX").setValue(tax.field("TAX-AMOUNT").value);
                    }),
                    StepInstruction.display(18, "NET PAY COMPLETE"),
                    StepInstruction.ret(19)
            ));
        }

        static ProgramModel taxcalc() {
            List<String> lines = Arrays.asList(
                    "IDENTIFICATION DIVISION.",
                    "PROGRAM-ID. TAXCALC.",
                    "DATA DIVISION.",
                    "LINKAGE SECTION.",
                    "01 PAYROLL-RECORD.",
                    "   05 EMPLOYEE-ID      PIC 9(6).",
                    "   05 GROSS-PAY        PIC 9(5)V99.",
                    "   05 STATE-CODE       PIC X(2).",
                    "01 TAX-RESULT.",
                    "   05 TAX-RATE         PIC 9V9999.",
                    "   05 TAX-AMOUNT       PIC 9(5)V99.",
                    "PROCEDURE DIVISION USING PAYROLL-RECORD TAX-RESULT.",
                    "    DISPLAY 'CALCULATING TAX'.",
                    "    CALL 'RATELOOK' USING TAX-RESULT.",
                    "    COMPUTE TAX-AMOUNT = GROSS-PAY * TAX-RATE.",
                    "    GOBACK.");
            return new ProgramModel("TAXCALC", "Tax calculation extraction candidate", lines, List.of(
                    StepInstruction.display(12, "CALCULATING TAX"),
                    StepInstruction.call(13, "RATELOOK"),
                    StepInstruction.compute(14, frame -> {
                        DataRecord payroll = frame.record("PAYROLL-RECORD");
                        DataRecord tax = frame.record("TAX-RESULT");
                        double grossPay = Double.parseDouble(payroll.field("GROSS-PAY").value);
                        double rate = Double.parseDouble(tax.field("TAX-RATE").value);
                        tax.field("TAX-AMOUNT").setValue(String.format("%.2f", grossPay * rate));
                    }),
                    StepInstruction.ret(15)
            ));
        }

        static ProgramModel ratelook() {
            List<String> lines = Arrays.asList(
                    "IDENTIFICATION DIVISION.",
                    "PROGRAM-ID. RATELOOK.",
                    "DATA DIVISION.",
                    "LINKAGE SECTION.",
                    "01 TAX-RESULT.",
                    "   05 TAX-RATE         PIC 9V9999.",
                    "LOCAL-STORAGE SECTION.",
                    "01 LOOKUP-WORK.",
                    "   05 TABLE-NAME       PIC X(8).",
                    "PROCEDURE DIVISION USING TAX-RESULT.",
                    "    DISPLAY 'LOOKUP TAX RATE'.",
                    "    MOVE 0.0725 TO TAX-RATE.",
                    "    GOBACK.");
            return new ProgramModel("RATELOOK", "Tax rate lookup extraction candidate", lines, List.of(
                    StepInstruction.display(10, "LOOKUP TAX RATE"),
                    StepInstruction.move(11, frame -> frame.record("TAX-RESULT").field("TAX-RATE").setValue("0.0725")),
                    StepInstruction.ret(12)
            ));
        }
    }

    private static final class StepInstruction {
        final int sourceLineIndex;
        final StepType type;
        final String message;
        final String callTarget;
        final FrameMutator mutator;

        private StepInstruction(int sourceLineIndex, StepType type, String message, String callTarget, FrameMutator mutator) {
            this.sourceLineIndex = sourceLineIndex;
            this.type = type;
            this.message = message;
            this.callTarget = callTarget;
            this.mutator = mutator;
        }

        static StepInstruction display(int sourceLineIndex, String message) {
            return new StepInstruction(sourceLineIndex, StepType.DISPLAY, message, null, frame -> {
            });
        }

        static StepInstruction move(int sourceLineIndex, FrameMutator mutator) {
            return new StepInstruction(sourceLineIndex, StepType.MOVE, null, null, mutator);
        }

        static StepInstruction compute(int sourceLineIndex, FrameMutator mutator) {
            return new StepInstruction(sourceLineIndex, StepType.COMPUTE, null, null, mutator);
        }

        static StepInstruction call(int sourceLineIndex, String target) {
            return new StepInstruction(sourceLineIndex, StepType.CALL, null, target, frame -> {
            });
        }

        static StepInstruction ret(int sourceLineIndex) {
            return new StepInstruction(sourceLineIndex, StepType.RETURN, null, null, frame -> {
            });
        }

        int displayLineNumber() {
            return sourceLineIndex + 1;
        }
    }

    private static final class StackFrame {
        final int depth;
        final ProgramModel program;
        final List<DataRecord> records;
        int pc;

        StackFrame(int depth, ProgramModel program, List<DataRecord> records) {
            this.depth = depth;
            this.program = program;
            this.records = new ArrayList<>(records);
        }

        StepInstruction currentInstruction() {
            if (pc < 0 || pc >= program.instructions.size()) {
                return null;
            }
            return program.instructions.get(pc);
        }

        int currentLineIndex() {
            StepInstruction instruction = currentInstruction();
            if (instruction == null && !program.instructions.isEmpty()) {
                return program.instructions.get(program.instructions.size() - 1).sourceLineIndex;
            }
            return instruction == null ? 0 : instruction.sourceLineIndex;
        }

        int currentDisplayLine() {
            return currentLineIndex() + 1;
        }

        DataRecord record(String name) {
            for (DataRecord record : records) {
                if (record.name.equals(name)) {
                    return record;
                }
            }
            throw new IllegalArgumentException("Missing record " + name + " in " + program.name);
        }

        @Override
        public String toString() {
            return "%2d  %-8s  line %03d  %s".formatted(depth, program.name, currentDisplayLine(), program.businessFunction);
        }
    }

    private static final class DataRecord {
        final String name;
        final String section;
        final List<CobolField> fields;

        DataRecord(String name, String section, List<CobolField> fields) {
            this.name = name;
            this.section = section;
            this.fields = fields;
        }

        static DataRecord payrollRecord() {
            return new DataRecord("PAYROLL-RECORD", "WORKING-STORAGE / LINKAGE", List.of(
                    new CobolField("EMPLOYEE-ID", "PIC 9(6)", "000000", 0, 6),
                    new CobolField("GROSS-PAY", "PIC 9(5)V99", "1250.00", 6, 7),
                    new CobolField("STATE-CODE", "PIC X(2)", "NY", 13, 2)
            ));
        }

        static DataRecord taxResult() {
            return new DataRecord("TAX-RESULT", "WORKING-STORAGE / LINKAGE", List.of(
                    new CobolField("TAX-RATE", "PIC 9V9999", "0.0000", 0, 6),
                    new CobolField("TAX-AMOUNT", "PIC 9(5)V99", "000.00", 6, 7),
                    new CobolField("TOTAL-TAX", "PIC 9(5)V99", "000.00", 13, 7)
            ));
        }

        static DataRecord calcWork() {
            return new DataRecord("CALC-WORK", "LOCAL-STORAGE", List.of(
                    new CobolField("ROUNDING-MODE", "PIC X(8)", "HALF-UP", 0, 8),
                    new CobolField("TRACE-SWITCH", "PIC X", "Y", 8, 1)
            ));
        }

        static DataRecord lookupWork() {
            return new DataRecord("LOOKUP-WORK", "LOCAL-STORAGE", List.of(
                    new CobolField("TABLE-NAME", "PIC X(8)", "TAXTAB", 0, 8)
            ));
        }

        CobolField field(String fieldName) {
            for (CobolField field : fields) {
                if (field.name.equals(fieldName)) {
                    return field;
                }
            }
            throw new IllegalArgumentException("Missing field " + fieldName + " in " + name);
        }

        String detailsText() {
            StringBuilder text = new StringBuilder();
            text.append(name).append(System.lineSeparator());
            text.append(section).append(System.lineSeparator());
            text.append("-".repeat(72)).append(System.lineSeparator());
            text.append(String.format("%-18s %-14s %-12s %-8s %-8s%n", "Field", "Picture", "Value", "Offset", "Length"));
            for (CobolField field : fields) {
                text.append(String.format("%-18s %-14s %-12s %-8d %-8d%n",
                        field.name, field.picture, field.value, field.offset, field.length));
            }
            text.append(System.lineSeparator());
            text.append("Conversion use: this is the contract a Java function must preserve.").append(System.lineSeparator());
            text.append("When a stack frame is selected, these values represent that frame's view of memory.");
            return text.toString();
        }

        String hexDumpText() {
            byte[] memory = memoryBytes();
            StringBuilder text = new StringBuilder();
            text.append("Hex dump for ").append(name).append("  (display bytes approximated as EBCDIC)").append(System.lineSeparator());
            text.append(System.lineSeparator());
            for (int row = 0; row < memory.length; row += 16) {
                text.append(String.format("%04X  ", row));
                StringBuilder chars = new StringBuilder();
                for (int i = 0; i < 16; i++) {
                    int index = row + i;
                    if (index < memory.length) {
                        int unsigned = memory[index] & 0xff;
                        text.append(String.format("%02X ", unsigned));
                        chars.append(printable(memory[index]));
                    } else {
                        text.append("   ");
                        chars.append(' ');
                    }
                }
                text.append(" |").append(chars).append('|').append(System.lineSeparator());
            }
            text.append(System.lineSeparator());
            for (CobolField field : fields) {
                text.append(String.format("%04X-%04X  %s%n",
                        field.offset,
                        field.offset + field.length - 1,
                        field.name));
            }
            return text.toString();
        }

        private byte[] memoryBytes() {
            int length = 0;
            for (CobolField field : fields) {
                length = Math.max(length, field.offset + field.length);
            }
            byte[] memory = new byte[length];
            Arrays.fill(memory, (byte) 0x40);
            Charset charset = ebcdic();
            for (CobolField field : fields) {
                String display = field.encodedDisplayValue();
                byte[] bytes = display.getBytes(charset);
                for (int i = 0; i < field.length && i < bytes.length; i++) {
                    memory[field.offset + i] = bytes[i];
                }
            }
            return memory;
        }

        private static Charset ebcdic() {
            try {
                return Charset.forName("Cp1047");
            } catch (Exception ignored) {
                return StandardCharsets.US_ASCII;
            }
        }

        private static char printable(byte value) {
            String decoded = new String(new byte[]{value}, ebcdic());
            char c = decoded.charAt(0);
            return Character.isISOControl(c) ? '.' : c;
        }

        @Override
        public String toString() {
            return name + "  [" + section + "]";
        }
    }

    private static final class CobolField {
        final String name;
        final String picture;
        final int offset;
        final int length;
        String value;

        CobolField(String name, String picture, String value, int offset, int length) {
            this.name = name;
            this.picture = picture;
            this.value = value;
            this.offset = offset;
            this.length = length;
        }

        void setValue(String value) {
            this.value = value;
        }

        String encodedDisplayValue() {
            String raw = value.replace(".", "");
            if (raw.length() > length) {
                return raw.substring(0, length);
            }
            if (picture.contains("X")) {
                return String.format("%-" + length + "s", raw);
            }
            return String.format("%" + length + "s", raw).replace(' ', '0');
        }
    }

    private static final class Breakpoint {
        final String programName;
        final int sourceLineIndex;

        Breakpoint(String programName, int sourceLineIndex) {
            this.programName = programName;
            this.sourceLineIndex = sourceLineIndex;
        }

        static Breakpoint fromFrame(StackFrame frame) {
            return new Breakpoint(frame.program.name, frame.currentLineIndex());
        }

        @Override
        public boolean equals(Object other) {
            if (this == other) {
                return true;
            }
            if (!(other instanceof Breakpoint breakpoint)) {
                return false;
            }
            return sourceLineIndex == breakpoint.sourceLineIndex
                    && Objects.equals(programName, breakpoint.programName);
        }

        @Override
        public int hashCode() {
            return Objects.hash(programName, sourceLineIndex);
        }

        @Override
        public String toString() {
            return programName + ":" + String.format("%03d", sourceLineIndex + 1);
        }
    }
}
