# Measure-TryStatement

## SYNOPSIS
Validates the try-statement block braces and new lines around braces.

## SYNTAX

```
Measure-TryStatement [-TryStatementAst] <TryStatementAst> 
 [<CommonParameters>]
```

## DESCRIPTION
Each try-statement should have the opening brace on a separate line.
Also, the opening brace should be followed by a new line.

## EXAMPLES

### EXAMPLE 1
```
Measure-TryStatement -TryStatementAst $ScriptBlockAst
```

## PARAMETERS

### -TryStatementAst
{{ Fill TryStatementAst Description }}

```yaml
Type: TryStatementAst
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

### [System.Management.Automation.Language.TryStatementAst]
## OUTPUTS

### [Microsoft.Windows.Powershell.ScriptAnalyzer.Generic.DiagnosticRecord[]]
## NOTES
None

## RELATED LINKS



