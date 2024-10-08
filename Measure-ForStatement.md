# Measure-ForStatement

## SYNOPSIS
Validates the for-statement block braces and new lines around braces.

## SYNTAX

```
Measure-ForStatement [-ForStatementAst] <ForStatementAst> 
 [<CommonParameters>]
```

## DESCRIPTION
Each for-statement should have the opening brace on a separate line.
Also, the opening brace should be followed by a new line.

## EXAMPLES

### EXAMPLE 1
```
Measure-ForStatement -ForStatementAst $ScriptBlockAst
```

## PARAMETERS

### -ForStatementAst
{{ Fill ForStatementAst Description }}

```yaml
Type: ForStatementAst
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

### [System.Management.Automation.Language.ForStatementAst]
## OUTPUTS

### [Microsoft.Windows.Powershell.ScriptAnalyzer.Generic.DiagnosticRecord[]]
## NOTES
None

## RELATED LINKS



