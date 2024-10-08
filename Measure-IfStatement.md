# Measure-IfStatement

## SYNOPSIS
Validates the if-statement block braces and new lines around braces.

## SYNTAX

```
Measure-IfStatement [-IfStatementAst] <IfStatementAst> 
 [<CommonParameters>]
```

## DESCRIPTION
Each if-statement should have the opening brace on a separate line.
Also, the opening brace should be followed by a new line.

## EXAMPLES

### EXAMPLE 1
```
Measure-IfStatement -IfStatementAst $ScriptBlockAst
```

## PARAMETERS

### -IfStatementAst
{{ Fill IfStatementAst Description }}

```yaml
Type: IfStatementAst
Parameter Sets: (All)
Aliases:

Required: True
Position: 1
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### CommonParameters
This cmdlet supports the common parameters: -Debug, -ErrorAction, -ErrorVariable, -InformationAction, -InformationVariable, -OutVariable, -OutBuffer, -PipelineVariable, -Verbose, -WarningAction, and -WarningVariable. For more information, see [about_CommonParameters](http://go.microsoft.com/fwlink/?LinkID=113216).

## INPUTS

### [System.Management.Automation.Language.IfStatementAst]
## OUTPUTS

### [Microsoft.Windows.Powershell.ScriptAnalyzer.Generic.DiagnosticRecord[]]
## NOTES
None

## RELATED LINKS



