# Measure-Hashtable

## SYNOPSIS
Validates all hashtables.

## SYNTAX

```
Measure-Hashtable [-HashtableAst] <HashtableAst[]> [<CommonParameters>]
```

## DESCRIPTION
Hashtables should have the correct format

## EXAMPLES

### EXAMPLE 1
```
Measure-Hashtable -HashtableAst $HashtableAst
```

## PARAMETERS

### -HashtableAst
{{ Fill HashtableAst Description }}

```yaml
Type: HashtableAst[]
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

### [System.Management.Automation.Language.HashtableAst]
## OUTPUTS

### [Microsoft.Windows.Powershell.ScriptAnalyzer.Generic.DiagnosticRecord[]]
## NOTES
None

## RELATED LINKS



